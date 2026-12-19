---
title: "Docker Fundamentals and Lab"
linkTitle: "Docker Fundamentals and Lab"
description: "Starting from the premise that a container is an isolated Linux process, connect shared kernels, the three-layer architecture, image layering and persistence, registry signing, and hands-on Linux installation observations."
date: 2026-12-18
draft: false
tags: [Study Notes, Linux, Docker, Containers, Networking]
---

When you first start learning Docker, the easiest trap to fall into is treating it as a "lighter virtual machine." That was my mental model too when I started reading [Docker — From Beginner to Practice](https://yeasy.gitbook.io/docker_practice) and installing Docker on a Linux server.

Once you try to reason from the "virtual machine" picture, though, several things stop making sense: why doesn't starting a container require booting a whole operating system first? Why can one Linux host run different Ubuntu versions or other distributions at the same time? And why does a container stop the moment its foreground process exits?

Pull these questions down to the underlying layer, and they all point to one premise: **a Docker container does not virtualize a full computer—it is essentially a special process isolated by the Linux kernel.** Once you work forward from that premise, architecture, image layers, data persistence, and the network interfaces and permissions that show up after installation all connect into one line.

![Docker fundamentals and hands-on practice: image layers, container processes, and registry networking](cover.png)

> [!NOTE]
> `<ip1>` and `<gateway>` in the interface and routing examples below are fictional placeholders.

## Shared Kernel and User Space {#shared-kernel}

To see how containers differ from virtual machines, split a complete Linux system into two layers:

- **Linux Kernel**: talks directly to hardware and handles process scheduling, memory management, device drivers, and system calls.
- **User Space**: sits above the kernel and contains the shell (such as Bash), system utilities, shared libraries (such as glibc), and user applications.

A traditional virtual machine installs and runs a separate kernel inside each guest, which makes every VM heavy and slow to boot. **A Docker image packages only user space, without an independent Linux kernel.** Every container shares the single kernel already running on the host.

That directly explains how different Linux distributions coexist on one host. Ubuntu 20.04, Ubuntu 24.04, and other distributions differ mainly in their user-space tools, Bash versions, and glibc libraries. Applications do not touch hardware directly; they request services from the kernel through a unified **system call interface**. As long as the host kernel supports the system calls and features that a user space expects, multiple distributions can run side by side on top of that same kernel.

## Isolation and Three-Layer Architecture {#isolation-and-arch}

Sharing one kernel immediately raises the next question: if a container is just a process on the host, what stops it from seeing host and neighbor processes, or consuming all CPU and memory on the machine?

To put a normal process inside a controlled boundary, the Linux kernel provides three built-in mechanisms:

1. **Namespaces (view isolation)**: restrict what resources a process can see so it behaves as if it has the machine to itself. Namespaces are divided into seven types:

| Namespace | Isolated Scope | Practical Effect |
| --- | --- | --- |
| `PID` | Process IDs | Cannot see host or other containers' processes |
| `NET` | Networking | Gets its own network interfaces, IPs, and routes |
| `MNT` | Mount points | Gets an independent filesystem mount view |
| `UTS` | Hostname | Can set its own hostname |
| `IPC` | Inter-process communication | Isolates shared memory, message queues, and other IPC resources |
| `USER` | User and group IDs | Supports mapping identities across container boundaries |
| `CGROUP` | Cgroup hierarchy view | Isolates the cgroup view visible to the process |

2. **Cgroups (resource limits)**: hiding neighbors is not enough; the kernel also caps and accounts for CPU, memory, disk I/O, and related resources so one container cannot starve the host.
3. **Seccomp (syscall filtering)**: restricts which system calls the process is allowed to invoke, narrowing the attack surface.

When you run `docker run`, which component actually configures those three kernel mechanisms? Under the hood, execution flows through three layers:

![Docker container launch chain and layered image-container structure](docker-architecture.png)
{caption="Left: Docker, containerd, and runc step through Linux kernel mechanisms to launch a process; right: a container adds a writable layer above read-only image layers while sharing the host kernel"}

At the top, **Docker** handles overall management and the user-facing interface. In the middle, **containerd** is a container runtime manager responsible for pulling and unpacking images as well as the full container lifecycle—creating, starting, stopping, monitoring, managing stdio, and deleting containers. At the bottom, **runc** is the low-level container runtime that creates the process, configures Namespaces, Cgroups, and Seccomp, and launches the actual application inside the container (such as Nginx).

Splitting out `containerd` keeps the design manageable because Docker must track many long-running containers at once. Packing every low-level launch and lifecycle detail into Docker itself would make the architecture overly complex; delegating lifecycle management to `containerd` and kernel-level process creation to `runc` keeps responsibilities separated. One detail worth keeping clear: Namespaces, Cgroups, and Seccomp are **Linux kernel capabilities**—`runc` configures and invokes them rather than implementing isolation itself.

## Image Layers and Data Persistence {#layers-and-data}

With container execution clear, the next question is where a container's files come from—which brings us to the relationship between an **image** and a **container**.

An image is a read-only user-space template. If changing one line of application code forced Docker to pack the entire filesystem tree and dependencies into one monolithic blob every time, builds and storage would be painfully wasteful. Instead, Docker stores images as **stacked read-only layers**.

Layering brings two direct benefits: when rebuilding an image after a change, Docker only re-executes from the changed layer onward and reuses cached layers before it; and when multiple images share the same base image, they also share those underlying read-only layers on disk.

Layers come from instructions in a **Dockerfile**, though not every instruction creates a new filesystem layer: `FROM` reuses layers from the base image, `RUN` and `COPY` typically create new filesystem layers, while `CMD` and `ENV` mainly update image metadata and do not necessarily add a filesystem layer. Following the cache rule leads to a practical habit when writing Dockerfiles: **put steps that change frequently near the end (the upper layers)**. Placing volatile steps early invalidates the cache for everything below them on every edit.

A read-only image cannot record runtime writes on its own. Starting a container adds a **writable layer** on top of the read-only image stack to hold any filesystem changes made while running. Combine that writable layer with "a container is a process," and two common beginner pitfalls fall straight into place:

First, **why a container exits immediately when its command finishes**. **A container's lifecycle equals the lifecycle of its main process (PID 1).** Docker is built around running one focused service or task per container rather than booting a background operating system like a VM. When that foreground main process exits, the container normally stops.

Second, **why deleting a container loses its data**. Stopping a container keeps its writable layer intact, but deleting the container removes that writable layer permanently. Important data—such as database files or persistent configs—must therefore live outside the container lifecycle. Two mechanisms are commonly used:

- **Volumes**: created and managed by Docker, for example `docker run -v mydata:/var/lib/mysql mysql`. Docker creates a volume named `mydata` and mounts it at `/var/lib/mysql` inside the container, so the data survives even if the container is deleted.
- **Bind Mounts**: map a host directory directly into the container, for example `docker run -v /host/path:/container/path nginx`, so the container reads and writes the corresponding directory on the host.

## Registry Distribution and Image Signing {#registry-and-trust}

Once an image builds and runs on one machine, the next practical question is how to ship it to another server.

That relies on an image distribution service, where three terms are easy to mix up: a **Registry** is the service that stores and distributes images (with **Docker Hub** as the default public registry); a **Repository** is a collection of images for the same software; and a **Tag** identifies a version, defaulting to `latest` when omitted.

Pulling directly from overseas Docker Hub servers is often slow. A **Registry Mirror** sits as a caching proxy between Docker Hub and your host. Even on a cache miss during the first pull, mirrors typically optimize network routing, so downloads are still faster than pulling directly.

When multiple servers need to share custom images without rebuilding on every machine or uploading to Docker Hub, you can run a **private Registry** in five steps—build, start `registry:2`, retag, push, and pull:

```bash
docker build -t myapp:v1.0 .
docker run -d -p 127.0.0.1:5000:5000 --name registry registry:2
docker tag myapp:v1.0 localhost:5000/myapp:v1.0
docker push localhost:5000/myapp:v1.0
docker pull localhost:5000/myapp:v1.0
```

Before running an image pulled over the network on another machine, two checks matter: does it contain known vulnerabilities, and did it actually come from a trusted publisher without tampering in transit?

Vulnerability scanners such as Trivy or Docker Scout handle the first check, while **image signing** handles the second. Image signing builds on asymmetric cryptography: the publisher signs the image with a private key, and the deploying host verifies the signature with the public key to confirm trusted origin, integrity in transit, and exact version match. Putting those steps together gives a standard security pipeline: build the image from a Dockerfile → scan for known vulnerabilities → sign with Cosign → push to the Registry → verify with the public key before deployment → run the container.

## Linux Installation and Network Observations {#linux-lab}

Installing Docker on a real Linux server ties nearly every setup step and system change right back to the mechanics above.

First comes configuring the package repository. Before adding Docker's official APT repository, you install `ca-certificates` and import Docker's official `GPG public key`. This follows the same trust model as image signing: `ca-certificates` acts as a list of trusted root certificates for verifying HTTPS servers and avoiding spoofed endpoints, while the `GPG public key` verifies repository metadata and package signatures before APT installs Docker.

Second comes permissions. After installation, the Docker CLI and daemon communicate by default over a Unix socket at `/var/run/docker.sock`, typically owned by `root` and group `docker`, so only `root` and members of the `docker` group can access it. Two caveats are easy to overlook:

- **The `docker` group grants near-`root` control over the host**, so never add untrusted users to it casually.
- **Adding your user to the `docker` group does not apply to the current SSH session automatically**—you need to log in again or refresh group membership for it to take effect.

Third comes networking. Earlier we noted that each container gets its own `NET` Namespace. After installing Docker and running `ip addr` on the server, alongside the loopback interface `lo` (`127.0.0.1`) and the primary interface `eth0` (`<ip1>/24`), a new virtual bridge created by Docker appears: **`docker0` (`172.17.0.1/16`)**.

Networking also brings an important firewall caveat: **Docker manages Linux firewall rules on its own**, so ports exposed by containers are not necessarily protected by the host's existing firewall rules. Finally, checking the IPv4 routing table with `ip route` highlights the key default route entry:

```text
default via <gateway> dev eth0 proto static metric 100
```

Read piece by piece, packets that do not match a more specific route (`default`) leave through `eth0` (`dev eth0`) and are forwarded to gateway `<gateway>` (`via`), with `metric 100` serving as a route priority reference where lower values are generally preferred.
