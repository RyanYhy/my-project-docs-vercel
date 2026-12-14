---
title: "Three Network Troubleshooting Tools: ping, Traceroute, and NC"
linkTitle: "Three Network Tools"
description: "Use ping for reachability, Traceroute for the path in between, then NC or Test-NetConnection to check whether a specific service port can establish TCP."
date: 2026-12-08
lastmod: 2026-12-14
draft: false
tags: [study notes, networking, troubleshooting]
---

When a server stops responding, the first instinct is usually to run `ping` and assume the network is fine if replies come back. Yet `ping` speaks ICMP—a reply only shows the host is alive and the ICMP path roughly works, not that SSH or web ports can accept connections.

To actually narrow down “cannot connect,” chain three tools from coarse to specific: **ping checks reachability, Traceroute shows where the path stalls, and NC / `Test-NetConnection` tests whether a target port can establish a connection.**

![Three troubleshooting steps: ping, Traceroute, and NC](cover.png)

> [!NOTE]
> Names such as `ip1`, `192.168.1.100`, and `xxx.example.com` in this post are fictional placeholders.

![Order of the three tools](tools-flow.png)
{caption="First check reachability, then the path in between, then a specific port"}

## 1. ping: Check Whether the Host Is Alive {#ping}

`ping` checks whether a destination is reachable, along with round-trip latency and packet loss.

There is one boundary to keep in mind: it uses **ICMP**. A successful ping only means the host is online and the ICMP path is up—it says nothing about whether TCP services on ports 22, 80, or 8080 can connect.

## 2. Traceroute: See Which Hop Slows Down or Drops {#traceroute}

`ping` gives only an end-to-end answer without showing what sits in between. `Traceroute` increments TTL hop by hop to probe routers along the path, listing every hop and its response time so you can spot where latency spikes or where the route breaks.

The command varies slightly by platform:

- Windows: `tracert xxx.example.com`
- Linux / macOS: `traceroute xxx.example.com`

Each output line represents one hop: the first column is the hop number, the next three numbers are response times from three probes, and the last column is the router's IP or hostname.

Watch out for a common false alarm: **seeing `*` on intermediate hops does not automatically mean a failure.** Many routers intentionally rate-limit or ignore ICMP probes while forwarding regular traffic fine. Look at whether later hops recover and whether latency jumps sharply before blaming a route segment or cross-ISP link.

## 3. NC / Test-NetConnection: Verify a Specific Port {#nc}

Once the route looks fine, test the service itself. One server may run SSH on port 22, web services on 80 and 443, and your own app on port 8080. `ping` cannot test those ports, whereas Netcat (NC) and `Test-NetConnection` test directly whether TCP (and UDP with NC) can connect—making them the right tool whenever ping works but a service times out or a firewall may be blocking a port.

Windows does not include Netcat by default, so PowerShell's built-in `Test-NetConnection` is the quickest option:

```powershell
Test-NetConnection ip1 -Port 22
```

When NC is available locally, probe a port directly with:

```bash
nc -vz 192.168.1.100 8080
```

### A Minimal TCP Two-Way Demo with NC {#nc-demo}

Beyond port probes, NC can spin up a tiny two-way TCP exchange to confirm basic transport between two machines:

1. Start listening on port 8080 on computer A:

```bash
nc -l 8080
```

2. Connect from computer B (replacing the IP with computer A's address):

```bash
nc 192.168.1.100 8080
```

3. Type `Hello Server!` on B and it shows up immediately on A; typing on A sends text back to B.

Running these three tools in order quickly pins a failure to reachability, the path in between, or the target port. For how this sequence plays out on a real outage, see the follow-up case study: [Remote Ubuntu Server Network Diagnosis](../ping-ok-tcp-fail/).
