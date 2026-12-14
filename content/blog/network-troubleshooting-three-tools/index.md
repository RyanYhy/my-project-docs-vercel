---
title: "网络排查三大工具：ping、Traceroute、NC"
linkTitle: "网络排查三大工具"
description: "先用 ping 看能不能到，再用 Traceroute 看中间经过哪一段，最后用端口探测确认某个服务端口能不能建起 TCP。"
date: 2026-12-08
lastmod: 2026-12-14
draft: false
tags: [学习笔记, 网络, 排查]
---

排查连不上服务器时，很多人习惯先 `ping` 一下，看到通了就以为网络没问题。可 `ping` 走的是 ICMP，它通了只说明机器还活着、ICMP 路由大致正常，根本不代表 SSH 或网页端口能连上。

真要把“连不上”拆开定位，需要把三个工具串成一条由粗到细的排查链：**ping 看能不能到、Traceroute 看卡在哪一段、NC / `Test-NetConnection` 看具体端口能不能建起连接。**

![ping、Traceroute、NC 三个排查步骤](cover.png)

> [!NOTE]
> 文中的 `ip1`、`192.168.1.100`、`xxx.example.com` 等均为虚构示例。

![三个工具的使用顺序](tools-flow.png)
{caption="先看能不能到，再看中间路径，最后测具体端口"}

## 1. ping：先看目标活不活着 {#ping}

`ping` 用来确认目标是否可达，顺便看延迟和丢包率。

关键边界只有一条：它走的是 **ICMP**。能 ping 通，只说明“目标机器大致在线、ICMP 这条路通着”，绝不等价于这台机器上的 22、80、8080 等 TCP 服务能连上。

## 2. Traceroute：看数据包卡在哪一段 {#traceroute}

`ping` 只给终点结果，不知道中间经过了谁。`Traceroute` 靠逐跳递增 TTL 探测沿途路由器，把数据包从本机到目标服务器经过的每一跳和耗时列出来，帮你判断延迟是从哪一跳突然飙高，或者路径断在了哪一段。

不同系统的命令略有差别：

- Windows：`tracert xxx.example.com`
- Linux / macOS：`traceroute xxx.example.com`

输出里每一行代表一个网络跳点（Hop）：第一列是第几个路由节点，中间三个时间是三次探测的响应耗时，最后一列是路由器地址或名称。

有个很常见的误判要避开：**中间某些跳出现 `*`，不一定意味着网络故障。** 不少路由器会主动屏蔽或限制 ICMP 探测报文，但正常的数据转发完全没问题。只有结合后续跳点是否恢复、延迟是否突然放大，才能判断是不是某段路由或跨网链路出了异常。

## 3. NC / Test-NetConnection：确认具体端口能不能建连 {#nc}

路由大致通了，下一步才轮到具体服务。一台服务器可能同时跑着 22 端口的 SSH、80 / 443 的 Web 服务，或者自己写的 8080 端口程序。`ping` 测不到这些应用端口，而 Netcat（NC）和 `Test-NetConnection` 可以直接测试 TCP（NC 也支持 UDP）连接能不能建起来，常用来排查“ping 得通但服务连不上”或防火墙拦端口的问题。

Windows 默认没有装 NC，测端口连通性最顺手的是 PowerShell 自带的 `Test-NetConnection`：

```powershell
Test-NetConnection ip1 -Port 22
```

如果本机装了 NC，也可以直接探测端口：

```bash
nc -vz 192.168.1.100 8080
```

### 用 NC 做一次最简单的 TCP 双向通信 {#nc-demo}

除了测端口，NC 还能快速搭一个极简的 TCP 通信测试，用来确认两台机器间的基础传输是否通畅：

1. 在 A 电脑上启动 8080 端口监听，等待连接：

```bash
nc -l 8080
```

2. 在 B 电脑上主动连接 A（把 IP 换成 A 的实际地址）：

```bash
nc 192.168.1.100 8080
```

3. 在 B 电脑终端输入 `Hello Server!`，A 电脑就会立刻收到；反过来 A 输入内容，B 也能收到。

这三个工具按顺序走下来，能很快把“网络不通”缩小到“可达性、中间路径、还是目标端口”三个层面之一。具体放到真实故障里怎么一步步用，可以看下一篇实战记录：[远程 Ubuntu 服务器网络诊断](/blog/ping-ok-tcp-fail/)。
