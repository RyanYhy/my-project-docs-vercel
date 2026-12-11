---
title: "Remote Ubuntu Server Network Diagnosis"
linkTitle: "Remote Server Diagnosis"
description: "A remote Ubuntu host answered ping, while SSH and several TCP ports all timed out. Using ping, Traceroute, port checks, and captures on both ends, the failure was narrowed to the return path of the three-way handshake."
date: 2026-12-09
lastmod: 2026-12-11
draft: false
tags: [study notes, networking, TCP, SSH, troubleshooting]
---

I maintain a remote Ubuntu machine overseas over SSH. One day, connecting through a phone hotspot, I hit an awkward failure: ping worked with a few hundred milliseconds of latency and zero packet loss, yet SSH on custom port `<port1>` and several other common TCP ports on the same host all timed out. Changing the listening port made no difference.

Stranger still, switching to another network egress let TCP connect right away, and hitting the listening port on `127.0.0.1` from the server itself worked too. The machine was alive, the daemons were running, and the host firewall allowed the ports—only remote TCP over the path “current phone hotspot → this server” was dead.

![Remote Ubuntu network diagnosis: ICMP works, TCP return path breaks](cover.png)

> [!NOTE]
> Placeholders such as `ip1`, `<port1>`, `<exit-a>`, and `<exit-b>` in this post are fictional.

## Narrowing It Down to the TCP Handshake {#narrow-down}

Network equipment handles ICMP and TCP separately. A ping reply only shows the host is up and the ICMP route roughly works. Web traffic and SSH rely on TCP, which begins with a three-way handshake. When handshake packets get dropped mid-flight, the client simply waits until it times out instead of returning “connection refused.”

Following the order from [Three Network Troubleshooting Tools](../network-troubleshooting-three-tools/), I ran the baseline checks first:

1. **ping**: replies came back with no loss and acceptable latency.
2. **Traceroute**: packets reached close to the target. A few intermediate hops printed `*`, which does not necessarily mean a fault—some routers intentionally ignore ICMP probes. At least for ICMP, the path was up.
3. **Port check**: on Windows I ran:

```powershell
Test-NetConnection ip1 -Port <port1>
```

The output looked like:

```text
PingSucceeded    : True
TcpTestSucceeded : False
```

Putting all three entry points side by side:

| Method | TCP result |
| --- | --- |
| Direct connect over the phone hotspot | timeout |
| Connect again after switching egress | can establish |
| Access 127.0.0.1 on the server itself | can establish |

That ruled out a crashed service or a local rejection on the server. Still, a port check alone only proves the TCP handshake failed; it cannot tell which step broke:

- The outgoing SYN was dropped by an intermediate network or the provider's upstream firewall (security groups, DDoS protection, or ACLs);
- The server received SYN but never replied with SYN-ACK;
- The server sent SYN-ACK, but the return packet never reached my laptop.

Quite a few hops sit on that chain:

```text
local machine → local NAT / router → ISP network → provider upstream firewall → server host firewall → SSH and other services
```

Because switching egress fixed TCP immediately, different sources hitting the same machine behaved differently. **An abnormal egress path or upstream filtering against the source address** became the top suspect.

## Getting Past SSH and Capturing on Both Ends {#capture}

When the whole TCP path is timing out, ordinary SSH cannot get in. Fortunately, the cloud panel's **VNC / web console** runs over the VM console channel rather than the broken TCP route. Once logged in there, I verified the services and local firewall first:

```bash
ss -lntp
systemctl status ssh --no-pager
ufw status verbose
```

Everything on the host looked clean. The only way to tell whether packets were dying on the way out or the way back was to capture on both ends at the same time.

I checked the phone hotspot's current public IPv4 address using a public IP lookup, labeled it `<exit-a>`, and ran a filtered capture on the server:

```bash
sudo tcpdump -ni any 'host <exit-a> and tcp port <port1>'
```

With `tcpdump` running, I triggered `Test-NetConnection` again from Windows. The server kept printing:

```text
In  ... Flags [S]
Out ... Flags [S.]
Out ... Flags [S.]
```

Incoming SYN (`Flags [S]`) arrived and outgoing SYN-ACK (`Flags [S.]`) left the interface, yet the client's final ACK (`Flags [.]`) never showed up, so both sides kept retrying. That immediately crossed off the first two guesses: SYN made it to the server, and the server answered.

Did that SYN-ACK ever reach my laptop? I opened Wireshark on the Windows WLAN interface to check:

- Outgoing SYNs from this machine (`tcp.flags.syn == 1 && tcp.flags.ack == 0`): **present**.
- Returning SYN-ACKs from the server (`ip.src == ip1 && tcp.flags.syn == 1 && tcp.flags.ack == 1`): **nothing**.

Combining both captures pinned down the break:

| Step | Result |
| --- | --- |
| Windows sends SYN | success |
| Server receives SYN | success |
| Server sends SYN-ACK | success |
| Windows captures SYN-ACK | not observed |

![TCP three-way handshake: SYN, SYN-ACK, ACK](tcp-handshake.png)
{caption="In this failure, the first two steps appeared on the server, while the local NIC never received step 2 on the return path"}

The drop sat squarely on the return path between the server's outbound NIC and my WLAN capture point.

One personal aside here: I had done Wireshark labs in a computer-networks class before, mostly following a handout to capture packets between a VM and the host without much motivation. Running into a real case where TCP was half-alive yet refused to connect finally made the point of watching both ends of a handshake click.

## December 9: It Recovered Without Any Config Change {#recovered}

Before I could dig further into the return path, I tested again on December 9—the port probe passed and SSH logged straight in. Server-side configuration had barely changed. The only difference was that the same phone hotspot's public egress IP had shifted from `<exit-a>` to `<exit-b>`.

Why does the same hotspot change its public IP? Mobile traffic usually sits behind carrier-grade NAT (**CGNAT**). Because public IPv4 addresses are scarce, carriers do not assign a dedicated public IP to every phone; instead, many subscribers share a pool of public egress addresses. Connecting a laptop through a phone hotspot often sends traffic through two layers of NAT:

```text
laptop → phone-hotspot NAT → carrier CGNAT → public IP → Internet
```

Since that public egress is neither exclusive nor fixed, rotating to another egress IP later is completely normal. (Strictly speaking, seeing a private IP locally and a different public IP externally only confirms NAT happened; one lookup alone cannot prove it is carrier-grade, though on a mobile hotspot CGNAT is the usual mechanism.)

![Diagnosis flow from the symptom to a lost return path](diagnose-flow.png)
{caption="Full diagnosis path: ICMP worked, TCP failed, captures on both ends isolated a return-path drop, and the connection recovered after the egress IP changed"}

Because the link recovered on its own, I could no longer reproduce the broken state and will have to keep capturing if it returns. Even so, two facts stood firm: the server process had not crashed, and on the earlier `<exit-a>` egress or CGNAT path, returning SYN-ACK packets were being filtered or dropped before reaching my machine.

In the end, a vague “SSH won't connect” narrowed down to one missing return hop in the three-way handshake—and left a practical reminder: **when a remote service suddenly stops responding, the fault is not always in a config you touched; your own egress path can change under you.**
