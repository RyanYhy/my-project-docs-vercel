---
title: "网络排查三大工具：ping、Traceroute、NC"
linkTitle: "网络排查三大工具"
description: "先用 ping 看能不能到，再用 Traceroute 看中间经过哪一段，最后用端口探测确认某个服务端口能不能建起 TCP。"
date: 2026-12-08
draft: false
tags: [学习笔记, 网络, 排查]
---

12月8日把网络排查里常用的三个工具放在一起整理：ping、Traceroute，以及用来测端口的 NC / `Test-NetConnection`。后面 12月9日那篇远程 Ubuntu 网络诊断，就是按这个顺序一点点测的。

![ping、Traceroute、NC 三个排查步骤](cover.png)

> [!NOTE]
> 文中的 `ip1`、`192.168.1.100`、`xxx.example.com` 等均为虚构示例。

![三个工具的使用顺序](tools-flow.png)
{caption="先看能不能到，再看中间路径，最后测具体端口"}

## ping：检查网络是否可达 {#ping}

ping 用来观察目标是否可达，以及延迟和丢包率。

它走的是 ICMP。能 ping 通，只说明“机器大致还在、ICMP 这条路大致通”，并不等于 SSH、网页或其他 TCP 服务一定能连上。

## Traceroute：追踪路由路径 {#traceroute}

它解决的问题是：数据包从这台电脑到目标服务器，中间究竟经过了哪些设备？在哪一段开始出问题？

ping 只能告诉你最终能不能到达目标。Traceroute 可以进一步告诉你中间经过了哪些路由器，以及每一段的响应时间。

核心原理是 TTL。

Windows：

```text
tracert xxx.example.com
```

Linux / macOS：

```text
traceroute xxx.example.com
```

每一行代表一个网络跳点（Hop）：

- 第一列：第几个路由节点
- 后面三个时间：三次探测的响应时间
- 最后一列：对应路由器的地址或名称

要注意：出现 `*` 不一定意味着网络故障。有些路由器会主动屏蔽或限制 ICMP 探测报文，实际转发数据仍然正常。

主要排查这些情况：

- 网络访问很慢：看看延迟从哪个节点开始明显增加
- 无法访问某个网站：看看路由路径是否能够到达目标
- 怀疑运营商网络故障：观察问题是否集中在某一段路由
- 怀疑跨网络访问异常：观察不同网络之间的路由情况

## NC：模拟网络连接 / 测端口 {#nc}

Traceroute 解决的是数据包经过哪些路由器的问题。NC 进一步解决：目标服务器的某个端口，到底能不能建立连接？

一台服务器可能同时运行多个网络服务，例如：

| 服务 | 端口 |
| --- | --- |
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| 自己开发的程序 | 8080 |

即使能够 ping 通这台服务器，也不代表它的 8080 端口可以正常访问。因为 ping 使用的是 ICMP，而 NC 可以测试 TCP、UDP 等网络通信。

Windows 默认没有安装 Netcat（NC）。最常用的端口连通性测试，可以用 PowerShell 自带的 `Test-NetConnection`：

```powershell
Test-NetConnection ip1 -Port 22
```

如果本机已经装了 NC，也可以这样测：

```bash
nc -vz 192.168.1.100 8080
```

### 用 NC 做一次最简单的 TCP 双向通信 {#nc-demo}

第一步：在 A 电脑上启动监听。

```bash
nc -l 8080
```

这意味着 A 电脑开始监听本地的 8080 端口，等待其他设备连接。

第二步：在 B 电脑上主动连接 A。

```bash
nc 192.168.1.100 8080
```

这里的 IP 换成 A 电脑的实际地址。

第三步：尝试发送数据。在 B 电脑输入：

```text
Hello Server!
```

A 电脑的终端就会收到同样的内容。反过来，A 也可以输入内容，B 就能收到。这就完成了一次最简单的 TCP 双向通信。

### NC 主要排查什么 {#nc-use}

- 服务器 ping 得通，但程序连接不上
- Web 服务的 80、443 端口是否开放
- SSH 的 22 端口是否能够连接
- 防火墙是否阻止了特定端口
- 自己开发的 TCP 客户端和服务端能否正常通信
- 两台电脑之间是否能够进行基本的数据传输

## 小总结 {#summary}

这三个工具可以串成一条线：ping 看可达和延迟，Traceroute 看中间路径，NC / `Test-NetConnection` 看某个端口能不能建起 TCP。下一篇 [远程 Ubuntu 服务器网络诊断](/blog/ping-ok-tcp-fail/) 会用到它们。
