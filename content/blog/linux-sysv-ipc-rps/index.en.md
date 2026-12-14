---
title: "OS Lab: Linux System V IPC"
linkTitle: Linux System V IPC
description: "Comparing Linux System V message queues, shared memory, and semaphores through an OS lab—the trade-offs, common API pitfalls, and two rock-paper-scissors designs."
date: 2026-11-15
lastmod: 2026-12-14
draft: false
tags: [study notes, operating systems, IPC, System V IPC]
---

Processes created by `fork()` each get an isolated address space. Changing an ordinary global variable in one process does nothing in the other—isolation protects processes, while breaking casual sharing. To exchange data or coordinate turns, processes rely on a shared kernel channel, and System V IPC is one of the first interfaces you meet on Linux.

System V IPC comes in three flavors: message queues, shared memory, and semaphores. None is simply “more advanced”—they trade **convenience against speed**. Comparing two ways to write the OS lab's rock-paper-scissors game makes that concrete: a message queue gives you blocking synchronization in a few lines, while shared memory runs fastest but demands two semaphores to keep reads and writes from colliding.

![Linux System V IPC: message queues, shared memory, semaphores, rock-paper-scissors, and producer-consumer](cover.png)

## Choosing Among the Three Mechanisms {#sysv-three}

Separating each mechanism's role first keeps the API arguments from blurring together:

- **Message queues**: move typed, bounded data blocks. Senders drop messages into a kernel queue and receivers pull by type, giving you **decoupling and ordering**. The cost is copying into the kernel and back out, making it the slowest of the three—yet for small, discrete control messages like game moves, it is usually the least work.
- **Shared memory**: the kernel carves out a physical region that processes map into their own address spaces with `shmat`. Writes show up on the other side immediately with **no kernel copy**, giving the highest speed. The catch is zero built-in synchronization: concurrent writes corrupt data unless you pair it with semaphores or your own locks.
- **Semaphores**: **carry no payload**; at bottom they are a **counter plus a wait queue**. A semaphore holds an integer indicating how many resources remain or whether a gate is open. Processes update it via `semop` and sleep when nothing is available—ideal for concurrency limits or acting as a traffic light for shared memory.

## Message Queues: Typed Delivery, `msgsz`, and `EINTR` {#msg-api}

Think of a kernel message queue as a linked list of nodes tagged with `mtype`. Three calls cover the lifecycle: `msgget` creates or fetches a queue ID, `msgsnd` appends a message, and `msgrcv` removes a matching one.

### 1. Creating and Sharing a Queue {#msgget}

```c
int msqid = msgget(IPC_PRIVATE, IPC_CREAT | 0600);
```

`IPC_PRIVATE` always creates a brand-new object rather than looking up an existing one; `IPC_CREAT` requests creation, and `0600` sets permissions.

For parent and child processes, the standard flow is: **the parent creates the queue, gets `msqid`, and then calls `fork()`**. The child inherits that identifier directly and both sides share the same queue without looking up keys. Only unrelated processes need to agree on a shared key or derive one with `ftok()` from a path and project ID—and `ftok()` does not guarantee uniqueness, so collisions still matter in practice.

### 2. Struct Layout, Payload Size, and Typed Receive {#msgsnd-msgrcv}

System V requires the first field of your message struct to be a `long` message type, positive when sending. The kernel knows nothing about your other fields; it simply reads that leading `long` by convention:

```c
struct Message {
    long mtype;
    int round;
    int move;
};
```

Watch one classic trap: **`msgsz` counts only the payload bytes and excludes the leading `mtype`**. Passing `0` for `msgflg` keeps the default behavior—blocking if the queue is full:

```c
msgsnd(msqid, msg, sizeof(struct Message) - sizeof(long), 0);
```

On the receive side, `msgrcv` adds `msgtyp` to select which message to pull. Assigning `mtype = 1` to player A's moves and `mtype = 2` to player B's keeps either side from reading its own message back:

| `msgtyp` | Meaning |
| --- | --- |
| `0` | First message in the queue, regardless of type |
| `> 0` | First message whose type equals that value |
| `< 0` | Among messages with type ≤ abs(`msgtyp`), the one with the smallest type |

Why allow negative `msgtyp`? It lets you **dequeue by priority** instead of strict FIFO order. Assign smaller `mtype` values to urgent tasks and larger ones to normal or low-priority work, and a negative `msgtyp` always pulls the highest-priority pending message first.

If no matching message is queued and `IPC_NOWAIT` is not set, the caller sleeps until a match arrives, a signal interrupts it, or the queue is removed.

### 3. Retry on Signals and Remove When Done {#eintr}

A process blocked in `msgsnd` or `msgrcv` is not spinning—the kernel parks it on a wait queue and schedules other ready work. A matching message satisfies the original wait; an incoming signal, however, forces the kernel to wake the process so it can run its own signal handler. Once the handler returns, the interrupted syscall usually comes back as `-1` with `errno == EINTR`.

The safe pattern is simple: **retry on `EINTR`, fail on anything else**:

```c
while (msgsnd(...) == -1) {
    if (errno == EINTR)
        continue;
    perror("msgsnd");
    return -1;
}
```

Finally, message queues live in the kernel and outlive the parent process. Always delete them explicitly so IPC resources do not leak:

```c
msgctl(msqid, IPC_RMID, NULL);
```

## Shared Memory: Getting an ID Is Not Mapping Yet {#shm-api}

`shmget` creates or fetches a shared segment, returning an identifier `shmid`—**not a pointer you can read or write yet**:

```c
int shmid = shmget(IPC_PRIVATE,
                   sizeof(struct SharedData),
                   IPC_CREAT | 0600);
```

Each process has its own virtual address space, so you still call `shmat` to map the segment and get a usable pointer (`(void *)-1` on failure):

```c
struct SharedData *shared = shmat(shmid, NULL, 0);
```

If the parent calls `shmat` before `fork()`, the child inherits the mapping; alternatively, parent and child can each attach the same `shmid` after `fork()`. Cleanup takes two steps: detach with `shmdt`, then remove the segment with `shmctl(..., IPC_RMID, ...)`.

## Semaphores: Wrapping P / V and How Linux Differs From Textbooks {#sem-api}

Create a set of two semaphores with `semget` so the child inherits `semid` across `fork()`, then initialize each index with `semctl` and `SETVAL`:

```c
int semid = semget(IPC_PRIVATE, 2, IPC_CREAT | 0600);

union semun {
    int val;
    struct semid_ds *buf;
    unsigned short *array;
};

union semun arg;
arg.val = 0;
semctl(semid, 0, SETVAL, arg);
semctl(semid, 1, SETVAL, arg);
```

`semop` does the actual increment or decrement using `struct sembuf` (which index, how much to change, and flags). Wrapping `semop` with `EINTR` retry into `sem_change`, then exposing `P` and `V`, keeps call sites clean:

```c
int sem_change(int semid, unsigned short num, short op)
{
    struct sembuf sb = {num, op, 0};

    while (semop(semid, &sb, 1) == -1) {
        if (errno == EINTR)
            continue;
        perror("semop");
        return -1;
    }
    return 0;
}

int P(int semid, unsigned short num)
{
    return sem_change(semid, num, -1);
}

int V(int semid, unsigned short num)
{
    return sem_change(semid, num, 1);
}
```

One detail often trips people coming straight from textbooks: **textbooks frequently store the count of waiting processes as a negative semaphore value, whereas Linux System V never lets P drive a semaphore below zero.** When no resource is available, the kernel puts the process on an internal wait queue instead of making `semval` negative. On Linux, **0 is legal and negatives are not**—same synchronization semantics, different bookkeeping.

## Back to Rock-Paper-Scissors: Comparing Both Designs {#rps}

Putting these mechanisms back into the rock-paper-scissors lab makes the trade-off immediate:

- **Message queue version**: the parent creates a queue and calls `fork()`. As player A, the parent sends a random move each round; as player B, the child reads A's move and sends its own back; the parent scores each round, prints the totals, and deletes the queue. **No extra semaphores are needed**—blocking in `msgsnd` and `msgrcv` enforces “read after the other side writes,” and distinct `mtype` values keep each player from reading its own move.
- **Shared memory + semaphore version**: shared memory acts as a shared table holding both moves and the round number, while two semaphores act as traffic lights—one signaling “A finished writing, B may read,” and the other signaling “B finished writing, A may read.” Without those two semaphores, shared memory is bare storage both sides can touch at once, and reads and writes collide immediately.
