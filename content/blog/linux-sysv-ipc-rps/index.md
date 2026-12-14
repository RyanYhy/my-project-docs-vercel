---
title: "操作系统实验：Linux System V IPC"
linkTitle: Linux System V IPC
description: "做操作系统实验时梳理 Linux System V IPC：消息队列、共享内存和信号量怎么取舍，常见参数坑有哪些，以及剪刀石头布的两种写法。"
date: 2026-11-15
lastmod: 2026-12-14
draft: false
tags: [学习笔记, 操作系统, 进程间通信, System V IPC]
---

`fork()` 出来的父子进程各有独立地址空间，一个进程改了普通全局变量，另一个根本看不到——独立地址空间保护了进程，也把协作拆开了。要让两个进程交换数据或配合顺序，只能借内核提供的公共通道，Linux 里最常碰到的一组就是 System V IPC。

System V IPC 主要有三类：消息队列、共享内存和信号量。它们不是谁更高级，而是在 **“传得省心”和“传得快”** 之间做不同取舍。拿操作系统实验里的双进程剪刀石头布一对比就能看清：用消息队列，几行代码就自带阻塞同步；换共享内存，速度最快，但必须补上两个信号量管读写顺序。

![Linux System V IPC：消息队列、共享内存、信号量，以及剪刀石头布与生产者-消费者](cover.png)

## 三类机制怎么选 {#sysv-three}

先把三者的定位分清，后面看接口参数才不容易乱：

- **消息队列**：传的是带类型标签、有边界的数据块。发送方丢给内核排队，接收方按类型取走，主打 **解耦与有序**。缺点是数据要先拷进内核、再拷回用户空间，三类里通常最慢；不过像剪刀石头布这种少量、离散的控制信息，它往往最省事。
- **共享内存**：内核划出一块物理内存，多个进程通过 `shmat` 映射进各自的地址空间。一边写完另一边立刻看见，中间 **没有内核拷贝**，速度最快。代价是“裸奔”——内核不管同步，两个进程同时写数据就会乱，必须配合信号量或自己加锁。
- **信号量**：**不传业务数据**，本质是 **计数器加等待队列**。它只维护一个整数，表示“还有几个资源可用”或“门开没开”；进程通过 `semop` 加减，不够就进睡眠等待。如果只是限制并发数，或给共享内存当“交通灯”，靠它就够了。

## 消息队列：按类型收发，注意 `msgsz` 和 `EINTR` {#msg-api}

内核里的消息队列可以想成一条链表，每个节点带着类型标签 `mtype`。核心就三个调用：`msgget` 创建或获取队列 ID，`msgsnd` 往队尾塞消息，`msgrcv` 按条件取走消息。

### 1. 创建与进程共享 {#msgget}

```c
int msqid = msgget(IPC_PRIVATE, IPC_CREAT | 0600);
```

`IPC_PRIVATE` 表示每次都新建一个独立对象，不查找也不复用旧对象；`IPC_CREAT` 是创建标志，`0600` 是权限。

父子进程的标准套路是：**父进程先创建拿到 `msqid`，再 `fork()`**。子进程直接继承这个标识符，双方共用同一条队列，不必再靠 key 去找。如果不是父子关系、没有继承链，两边才需要约定同一个 key，或者用 `ftok()` 根据路径和项目标识生成——注意 `ftok()` 不保证绝对唯一，实际使用还要考虑冲突。

### 2. 消息结构体、长度与按类型接收 {#msgsnd-msgrcv}

System V 要求消息结构体的第一个字段必须是 `long` 类型的消息类型，且发送时必须为正数。内核并不关心你后面放了什么业务字段，只按约定读开头那个 `long`：

```c
struct Message {
    long mtype;
    int round;
    int move;
};
```

这里很容易踩一个坑：**发送时传入的 `msgsz` 只算正文长度，不含开头的 `mtype`**。最后一个参数 `msgflg` 填 `0` 表示队列满时默认阻塞等待：

```c
msgsnd(msqid, msg, sizeof(struct Message) - sizeof(long), 0);
```

接收方 `msgrcv` 多出一个 `msgtyp` 参数，用来决定收哪一类。比如约定 `mtype = 1` 是玩家 A 的出拳、`mtype = 2` 是玩家 B 的出拳，双方就不会读到自己刚发出去的那条：

| `msgtyp` | 含义 |
| --- | --- |
| `0` | 收队列里第一条，不区分类型 |
| `> 0` | 收第一条类型恰好等于该值的消息 |
| `< 0` | 在类型不大于其绝对值的消息里，收类型最小的那条 |

很多人第一次看会疑惑为什么要设计 `< 0`：它是为了 **按类型优先级取消息**，不必死守发送顺序。把紧急、普通、低优先级任务标成从小到大的 `mtype`，接收方传一个负的 `msgtyp`，就能优先把紧急任务捞出来。

如果队列里暂时没有符合条件的消息、又没设 `IPC_NOWAIT`，调用进程就会进入睡眠，直到消息出现、收到信号，或者队列被删除。

### 3. 被信号打断时要重试，用完要手动删 {#eintr}

阻塞在 `msgsnd` 或 `msgrcv` 上时，进程不是在空转轮询，而是挂在内核等待队列里，CPU 去跑别的就绪进程。消息到来是原本等的条件满足了；可如果半路来了信号，内核必须先唤醒进程去跑它自己的信号处理函数。处理完返回后，原系统调用通常会返回 `-1` 并把 `errno` 置成 `EINTR`。

所以稳妥写法是判断一下：**是 `EINTR` 就重试，其他错误再报错退出**：

```c
while (msgsnd(...) == -1) {
    if (errno == EINTR)
        continue;
    perror("msgsnd");
    return -1;
}
```

另外，消息队列归内核管，父进程退出了它也不会自动消失，用完必须显式删除，避免残留 IPC 资源：

```c
msgctl(msqid, IPC_RMID, NULL);
```

## 共享内存：拿到 ID 后还得映射 {#shm-api}

创建或获取共享内存段用 `shmget`，但它返回的是标识符 `shmid`，**还不是能直接读写的内存地址**：

```c
int shmid = shmget(IPC_PRIVATE,
                   sizeof(struct SharedData),
                   IPC_CREAT | 0600);
```

每个进程有自己的虚拟地址空间，必须再调一次 `shmat` 把这块共享段映射进来，才能拿到指针（失败时返回 `(void *)-1`）：

```c
struct SharedData *shared = shmat(shmid, NULL, 0);
```

如果父进程在 `fork()` 前已经 `shmat`，子进程会继承这份映射；也可以 `fork()` 之后，父子各自拿同一个 `shmid` 调一次 `shmat`。用完同样要收尾：先 `shmdt` 解除映射，再用 `shmctl(..., IPC_RMID, ...)` 删掉共享内存段本身。

## 信号量：封装 P / V，以及和教材说法的差别 {#sem-api}

创建一个包含 2 个信号量的集合，同样可以靠 `fork()` 让子进程继承 `semid`，再用 `semctl` 的 `SETVAL` 给每个下标设初值：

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

真正做加减的是 `semop`，通过 `struct sembuf` 指定“操作第几个信号量、加减多少、标志是什么”。实际写代码时，把带 `EINTR` 重试的加减封成 `sem_change`，再包出 `P` 和 `V` 会顺手很多：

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

这里有一个和课本容易对不上的地方：**教材里常把等待进程的数量记在信号量的负数上，但 Linux System V 里的信号量值不能被 P 操作减成负数。** 资源不够时，内核直接把进程挂进自己的等待队列，而不是把 `semval` 往下减成负值。所以 Linux 里 **0 是合法值，负数才是不允许的**——两者表达的是同一套同步语义，只是记账方式不同。

## 回到剪刀石头布：两种写法的直观对比 {#rps}

把上面的机制放回实验里的剪刀石头布，就能直观看到“省心”和“裸内存配同步”的差别：

- **消息队列版**：父进程建好队列后 `fork()`。父进程当玩家 A，每轮随机出拳写进队列；子进程当玩家 B，收到 A 的出拳后再出拳发回去；父进程收齐判胜负，跑完若干轮输出结果并删队列。这套方案 **不需要额外加信号量**——`msgsnd` / `msgrcv` 的阻塞已经把“对方写好再读”交给内核处理，不同 `mtype` 又隔离了双方消息，不会误读自己刚发出的出拳。
- **共享内存 + 信号量版**：共享内存相当于双方“拼桌吃饭”，里面放本轮双方的出拳和局号；同时必须配上两个信号量当“交通灯”，一个管“A 写完通知 B 读”，一个管“B 写完通知 A 读”。少了这两个信号量，共享内存只是一块谁都能碰的裸内存，读写时机立刻会撞车。
