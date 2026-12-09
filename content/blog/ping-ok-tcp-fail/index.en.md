---
title: "Remote Ubuntu Server Network Diagnosis"
linkTitle: "Remote Server Diagnosis"
description: "A remote Ubuntu host answered ping, while SSH and several TCP ports all timed out. Using ping, Traceroute, port checks, and captures on both ends, the failure was narrowed to the return path of the three-way handshake."
date: 2026-12-09
draft: false
tags: [study notes, networking, TCP, SSH, troubleshooting]
---

On December 9 I wrote up a network diagnosis on a remote Ubuntu server. The symptom was familiar: ping worked, SSH did not, and several TCP ports on the same address timed out together. On December 8 I had organized [Three Network Troubleshooting Tools](../network-troubleshooting-three-tools/). This post follows that order, then adds captures on both ends and an unexpected recovery.

![Remote Ubuntu network diagnosis: ICMP works, TCP return path breaks](cover.png)

> [!NOTE]
> Placeholders such as `ip1`, `<port1>`, `<exit-a>`, and `<exit-b>` in this post are fictional.

## Symptom {#symptom}

There was a remote Ubuntu machine overseas, normally maintained over SSH. One day, from the current network (a phone hotspot):

- ping to the target still worked, with a few hundred milliseconds of latency
- SSH on a custom port `<port1>`, and several other common TCP ports on the same host, all timed out
- Changing the listening port did not help
- The service processes were running, and the host firewall already allowed the ports

It looked like “the machine is alive, but every remote TCP path is dead.”

## Separate ICMP and TCP First {#icmp-vs-tcp}

Network gear treats the two kinds of packets differently:

- **ICMP**: that is ping. A reply only means “the machine is still there, and routing is roughly fine.”
- **TCP**: the web, SSH, and similar services rely on it. A connection starts with a three-way handshake. If handshake packets are dropped, the symptom is endless timeout, not “connection refused.”

This case was the second kind. Two pieces of evidence:

1. Several TCP ports on the same address timed out together. If only one service had crashed, SSH would often still work.
2. After switching to another network egress, TCP could be established. Accessing the listening port on `127.0.0.1` on the server itself also worked. So the process was listening; the problem sat on the path “current network → this address.”

![TCP three-way handshake: SYN, SYN-ACK, ACK](tcp-handshake.png)
{caption="TCP three-way handshake. In this failure, the first two steps were visible on the server, but this machine never received step 2 on the return path"}

The overall diagnosis order looks like this:

![Diagnosis flow from the symptom to a lost return path](diagnose-flow.png)
{caption="From the symptom to captures on both ends: ICMP works, TCP fails, ending at a lost return path; later recovery after an egress IP change points to CGNAT / egress-path issues"}

Possible causes:

- The SYN request was dropped by an intermediate device
- The server received the request but did not return SYN-ACK
- The server returned SYN-ACK, but the return packet never reached this computer

## Measure with the Three Tools {#three-tools}

### 1. ping {#tool-ping}

The target replied, with no loss and acceptable latency. That only shows the ICMP path was roughly fine.

### 2. Traceroute {#tool-traceroute}

The route could reach near the target. Some hops showed `*`, which is not always a fault—some routers deliberately ignore ICMP probes. At least this showed that, in the ICMP sense, the path from the current network was up.

### 3. Port check {#tool-port}

On Windows:

```powershell
Test-NetConnection ip1 -Port <port1>
```

A result like:

```text
PingSucceeded    : True
TcpTestSucceeded : False
```

means ICMP is fine, but the TCP handshake never completed.

Comparison:

| Method | TCP result |
| --- | --- |
| Direct connect from the current network | timeout |
| Connect again after switching egress | can establish |
| Access 127.0.0.1 on the server itself | can establish |

## Three Directions {#directions}

**Direction 1: the current egress or ISP route has a TCP problem.**

The same server address behaves differently on different paths. Possible causes:

- the current egress limits a specific destination or TCP traffic
- an international egress route is abnormal
- an intermediate device drops TCP packets
- the provider's upstream filters certain source addresses

After switching egress, TCP worked. Different sources reaching the same machine behaved differently. So **source-address filtering by an upstream policy is a hypothesis worth checking first.**

**Direction 2: the provider's upstream firewall or security policy.**

Even if ufw / iptables on the server already allows the port, upstream may still have security groups, DDoS protection, or network ACLs. The chain looks like:

```text
local machine
  → local NAT / router
  → ISP network
  → provider upstream firewall
  → server host firewall
  → SSH and other services
```

**Direction 3: a return-path routing problem.**

SYN-ACK is lost on the way back to the client.

## How to Get In When SSH Fails {#console}

When the whole TCP path is dropped, normal SSH cannot get in. The cloud panel's **VNC / web console** often still works: it uses the virtual-machine console channel, not the TCP path that is being dropped.

Once inside, check that services are still up:

```bash
ss -lntp
systemctl status ssh --no-pager
ufw status verbose
```

## Captures on Both Ends: Which Step Failed {#capture}

First look up the current public egress and write it down as `<exit-a>` (any service that returns a public IPv4 is fine).

On the server, capture packets related to that egress and the target port:

```bash
sudo tcpdump -ni any 'host <exit-a> and tcp port <port1>'
```

Keep it running, then run `Test-NetConnection` once on Windows.

On the server side, something like this kept repeating:

```text
In  ... Flags [S]
Out ... Flags [S.]
Out ... Flags [S.]
```

There was no final client ACK (`Flags [.]`). That means:

1. The client SYN reached the server
2. The server SYN-ACK left the NIC
3. The server never received the client's final ACK
4. Both sides kept retrying

At that point it was only clear that the server had sent SYN-ACK, not whether it really arrived on Windows. So Wireshark was used on the local WLAN interface.

Only SYNs sent by this machine:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

There was data.

Only SYN-ACKs returning from the server:

```text
ip.src == ip1 && tcp.flags.syn == 1 && tcp.flags.ack == 1
```

There was no data.

In other words: **on the Windows WLAN interface, no TCP response from the server was observed.**

What was known then:

| Step | Result |
| --- | --- |
| Windows sends SYN | success |
| Server receives SYN | success |
| Server sends SYN-ACK | success |
| Windows captures SYN-ACK | not observed |

The interval to locate sat between “the server's send side” and “the WLAN capture point on this machine.”

One extra note: Wireshark labs in a computer-networks course mostly meant following steps to capture traffic between a VM and the host, without a strong reason. Hitting a real “TCP is half-alive but still cannot connect” case, then going back to capture, made the motive for watching the handshake on both ends much clearer.

## December 9: It Suddenly Recovered {#recovered}

Later checks succeeded: the port probe worked, and SSH could log in. Server-side configuration had barely changed, yet the connection recovered on its own.

The difference found while comparing was that the public egress address changed from `<exit-a>` to `<exit-b>`.

On the same phone hotspot, the public egress IP can change. To make that clear, NAT comes first, then **CGNAT** (Carrier-Grade NAT).

### First, NAT and CGNAT {#cgnat}

**NAT** turns the IP addresses used by devices on a private network into addresses that can be used on the public network. It is the bridge between inside and outside, and it exists because there are not enough public IPs to go around.

A home with 10 devices does not need 10 public IPs. One public IP plus different ports can represent many private-network connections at once. NAT can translate ports as well as IP addresses.

Private IPs are only for communication inside a LAN. They cannot be used directly as the source address on the public Internet. Common ranges include:

| Range | Example |
| --- | --- |
| 10.0.0.0/8 | 10.0.0.1 |
| 172.16.0.0/12 | 172.16.1.1 |
| 192.168.0.0/16 | 192.168.1.1 |

A public IP is an address that can be routed on the Internet. Home devices usually pass through a router doing NAT before they go out with a public IP.

Scale the home scene up. Many devices in one home sharing one public IP is home NAT. Thousands of a carrier's users sharing a pool of public IPs is carrier-grade NAT, or CGNAT. The core reason is still the same: there are not enough public IPv4 addresses.

| | Home NAT | Carrier-grade NAT (CGNAT) |
| --- | --- | --- |
| Who translates | home router | carrier gateway |
| Who it serves | devices inside one home | a large number of carrier users |
| What is shared | one public IP among home devices | public IPs among many users |
| Can the user control it | usually yes, on the home router | usually no, on the carrier gateway |

On a phone network, the egress is often not fixed. After traffic passes a CGNAT gateway, it is rewritten to some currently available public egress IP. When a computer goes online through a phone hotspot, it may even pass through NAT twice:

```text
computer
  → phone-hotspot NAT
  → carrier CGNAT
  → public IP
  → Internet
```

That is double NAT.

CGNAT also affects another kind of case: if you want the public Internet to reach a machine sitting behind a phone network over SSH, the carrier may not know which shared user should receive the connection, because one public IP may be used by many people at once. The main line of this diagnosis is not inbound hole-punching. It is this machine going outbound to a remote host, with the return path dropping packets. Conceptually, though, both are about an egress that is not exclusive and a path that is not fixed.

How to tell there may be address translation in the middle: if the address seen on the local machine is private, while a public IP lookup returns another public address, there has been at least one NAT hop. Whether that hop is CGNAT still depends on the carrier side. Strictly speaking, one lookup only confirms “there was NAT,” not that it must be carrier-grade.

### Back to This Case {#cgnat-case}

So on the same phone hotspot, the public egress changing from `<exit-a>` to `<exit-b>` is not strange. The stronger conclusion is that **a change in the mobile carrier egress address, and the matching path change**, caused both the failure and the recovery. Because the network had already recovered, the failure state could not be reproduced then; the rest has to wait for the next time it happens.

What could be established this time: the server received the TCP connection request normally, and the returning SYN-ACK was lost before it reached this machine. Together with the egress-address change, that points more to filtering or drops on the egress / CGNAT path than to a crashed process on the server.

## Summary {#summary}

It was no longer only “SSH cannot connect.” Narrowing with ping → Traceroute → port checks, then capturing on both the server and the local machine, can locate which step of the TCP three-way handshake failed. This time SYN and the server's outgoing SYN-ACK were present; what was missing was the hop back to the client. The later self-recovery after an egress IP change is also a reminder: **outages are not always caused by a config you changed. The egress path itself can change.**
