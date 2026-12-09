---
title: "Three Network Troubleshooting Tools: ping, Traceroute, and NC"
linkTitle: "Three Network Tools"
description: "Use ping for reachability, Traceroute for the path in between, then port checks to see whether a TCP service can connect."
date: 2026-12-08
draft: false
tags: [study notes, networking, troubleshooting]
---

On December 8 I put three common network troubleshooting tools side by side: ping, Traceroute, and NC / `Test-NetConnection`. The December 9 remote Ubuntu diagnosis post follows this order step by step.

![Three troubleshooting steps: ping, Traceroute, and NC](cover.png)

> [!NOTE]
> Names such as `ip1`, `192.168.1.100`, and `xxx.example.com` in this post are fictional placeholders.

![Order of the three tools](tools-flow.png)
{caption="First check reachability, then the path in between, then a specific port"}

## ping: Check Reachability {#ping}

ping is used to see whether a target is reachable, and to look at latency and packet loss.

It uses ICMP. A successful ping only means “the machine is roughly still there, and this ICMP path roughly works.” It does not mean SSH, a website, or any other TCP service can connect.

## Traceroute: Trace the Route {#traceroute}

It answers this: from this computer to the target server, which devices does the packet pass through, and where does the problem start?

ping only tells you whether the target can be reached in the end. Traceroute can further show which routers are on the way, and the response time of each hop.

The core idea is TTL.

Windows:

```text
tracert xxx.example.com
```

Linux / macOS:

```text
traceroute xxx.example.com
```

Each line is one hop:

- First column: hop number
- Next three times: three probe response times
- Last column: the router address or name

Note that seeing `*` does not always mean a network failure. Some routers deliberately block or limit ICMP probes, while still forwarding real traffic normally.

Typical uses:

- Access is slow: see from which hop latency rises sharply
- A site cannot be opened: see whether the route reaches the target
- Suspect an ISP issue: see whether the problem sits in one segment
- Suspect cross-network trouble: compare routes across different networks

## NC: Simulate a Connection / Test a Port {#nc}

Traceroute answers which routers a packet passes. NC goes one step further: can a specific port on the target actually establish a connection?

One server may run several network services, for example:

| Service | Port |
| --- | --- |
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| Your own program | 8080 |

Even if the server can be pinged, that does not mean port 8080 can be reached. ping uses ICMP, while NC can test TCP, UDP, and other traffic.

Windows does not ship with Netcat by default. For the most common port check, use PowerShell's built-in `Test-NetConnection`:

```powershell
Test-NetConnection ip1 -Port 22
```

If NC is installed locally:

```bash
nc -vz 192.168.1.100 8080
```

### A Minimal TCP Two-Way Demo with NC {#nc-demo}

Step 1: start listening on computer A.

```bash
nc -l 8080
```

Computer A now listens on local port 8080 and waits for another device.

Step 2: connect from computer B.

```bash
nc 192.168.1.100 8080
```

Replace the address with computer A's real address.

Step 3: send data. On B, type:

```text
Hello Server!
```

Computer A receives the same text. A can also type something for B to receive. That is a minimal TCP two-way exchange.

### What NC Is Mainly For {#nc-use}

- The server can be pinged, but a program cannot connect
- Whether web ports 80 and 443 are open
- Whether SSH port 22 can connect
- Whether a firewall is blocking a specific port
- Whether a homemade TCP client and server can talk
- Whether two computers can exchange basic data

## Summary {#summary}

These three tools form one line: ping for reachability and latency, Traceroute for the path in between, and NC / `Test-NetConnection` for whether a port can establish TCP. The next post, [Remote Ubuntu Server Network Diagnosis](../ping-ok-tcp-fail/), uses them on a real case.
