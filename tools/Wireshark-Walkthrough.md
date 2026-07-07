# Reading Traffic: A Wireshark Walkthrough

Wireshark captures and displays the traffic actually moving across a network interface, at the packet level, rather than the summarized version an application shows you. That distinction is the reason the tool exists. It applies in two settings you'll likely run into as a member: picking apart a packet capture handed to you in a CTF challenge, and watching your own home network to understand what's actually talking to what.

The two use cases pull in the same direction more often than not. A CTF teaches you to read unfamiliar traffic under time pressure, spot a signature, and pull out what matters. Reading your own home network teaches you what normal traffic looks like on equipment you already understand, so a departure from it actually stands out. Both are the same underlying skill, aimed at different targets.

This walkthrough goes from a blank install to reading a live capture, following a full conversation between your machine and a server, and recognizing a scan pattern when you see one. No prior networking background assumed. If you already know your way around a packet list, skip to whichever step you actually need.

One thing to know up front: in a CTF you'll usually be opening a capture file someone hands you, a `.pcap` or `.pcapng`, rather than capturing your own traffic. That's just File > Open instead of steps 1 through 5 below. Everything from step 6 onward, reading the panes, filtering, following streams, is identical whether the packets came from a live capture or a saved file. This walkthrough captures live so you can watch traffic appear as you generate it, which is the faster way to build intuition, but the reading skills transfer directly to any file you're given.

---

## 1. Confirm Wireshark can see traffic

Open Wireshark. Npcap, the packet capture driver, installs alongside it automatically. You'll land on a home screen listing network interfaces under "Capture," each with a small live traffic graph next to it if it's active.

If every interface shows a flat line, right click Wireshark's shortcut and run it as administrator. Capturing needs elevated permissions on Windows more often than not, and a flat line usually means permissions, not a dead interface.

![Wireshark home screen showing the interface list under Capture](screenshots/wireshark-step02-select-interface.png)

## 2. Pick the interface that's actually moving

You want the one with a heartbeat. A moving line means traffic is flowing right now. On a laptop that's almost always Wi-Fi. If you're running a VPN, you'll likely see a virtual adapter too; ignore it for now and pick your real Wi-Fi or Ethernet interface underneath it.

Why this matters beyond just picking the right dropdown option: a VPN adapter shows you traffic after it's already been wrapped and tunneled. Capturing on it instead of the real interface is one of the most common reasons a beginner's first capture looks nothing like the tutorial they're following.

## 3. Start the capture

Double click the interface, or select it and click the shark fin icon. Packets start scrolling immediately. That's normal, not a bug. Your machine talks to the network constantly even with nothing open: background apps checking for updates, the OS doing its own housekeeping, other devices on the network announcing themselves.

This ambient noise is worth sitting with for a second before you filter anything. In a CTF, this is the exact texture you'll be digging through when you're handed a pcap with no context: mostly irrelevant chatter, with the interesting packet buried somewhere inside it, never sitting conveniently at the top. On a home network, this baseline is what "normal" looks like on your own equipment. You cannot spot something wrong later if you never looked at what right looks like first.

![A fresh capture scrolling with unfiltered background traffic: ARP, mDNS, and other ambient chatter](screenshots/wireshark-step03-capture-started-sanitized.png)

## 4. Generate traffic on purpose

With the capture still running, open a browser and go to a plain HTTP site. `http://neverssl.com` exists specifically for this: it refuses to redirect to HTTPS, so you get a clean plaintext example on demand. In a second tab, load any normal HTTPS site. Then open a terminal and run:

```
ping google.com
nslookup google.com
```

Each of these produces a distinct, recognizable shape in the capture. ICMP for the ping, DNS for the lookup, plaintext HTTP for neverssl, an encrypted TLS handshake for the HTTPS site. Four different protocols, four different visual signatures, all in the same few seconds.

## 5. Stop the capture

Click the red square, same row as the shark fin. This freezes the list so you can scroll through it calmly instead of watching it scroll away from you.

## 6. Tour the three panes

Wireshark splits into three stacked sections.

- **Top, the packet list.** One row per packet: No., Time, Source, Destination, Protocol, Length, Info.
- **Middle, the packet details.** Click any row and this fills in with that packet's layers, stacked like an onion: Frame, Ethernet, IP, then whatever's riding on top of that, TCP or UDP, then whatever's riding on top of that, DNS or HTTP or TLS.
- **Bottom, the raw bytes.** Hex on the left, ASCII on the right. You won't lean on this much as a beginner, but it's worth knowing what it is: the actual bytes that crossed the wire, no interpretation layer between you and them. Everything in the middle pane is Wireshark's translation of what's sitting right here.

Filter to `dns`, click a row, and watch the middle pane populate.

![All three panes visible at once, with a DNS packet selected in the list and its layers shown in the details pane](screenshots/wireshark-step06-three-panes-dns.png)

Understanding this layering is the single most useful mental model in the whole tool. Every packet is a stack of smaller messages wrapped inside bigger ones, like a set of nested boxes. The outermost box gets you to the right machine on the network. The next one in gets you to the right program on that machine. The innermost one is the actual thing being said. Once that clicks, every protocol you look at afterward is just a variation on the same idea.

## 7. Filter the noise out

Type `dns` into the filter bar above the packet list and press Enter. The list shrinks to just DNS traffic. Try `http` next, then `icmp`. Clear the filter using the X on the right side of the bar to see everything again.

Filters are the actual skill here, more than any single protocol. A raw capture from even a quiet home network can run into the tens of thousands of packets in a few minutes. Nobody scrolls through that by hand. Learning to write a precise filter, narrow at first and then loosened only as needed, is what separates "I stared at this for an hour and found nothing" from "I found it in ninety seconds."

> **Filter logic gotcha**
>
> `not arp or mdns` does not exclude both ARP and mDNS. It gets parsed as "not arp, OR mdns," which still shows every mDNS packet, since anything matching either side of an OR gets included. The filter you actually want is `not arp and not mdns`. Boolean logic in display filters reads left to right the way you would expect in plain English, not the way you might expect from math class, and it is an easy habit to carry around wrong for years without anyone catching it.

## 8. Drill into a DNS packet

Filter to `dns` again. Find a row with "standard query" in the Info column. You'll see a pair: your request, then the matching answer shortly after. Click the query row, expand "Domain Name System (query)" in the middle pane, then expand "Queries" underneath it. The question name is spelled out in full.

![A DNS query packet with the Queries section expanded, showing the requested domain name spelled out](screenshots/wireshark-step08a-dns-query.png)

Click the matching response row, expand the same section, then expand "Answers." The resolved IP address sits right there, spelled out just as plainly.

![The matching DNS response with the Answers section expanded, showing the resolved IP addresses](screenshots/wireshark-step08b-dns-response-sanitized.png)

DNS is one of the first things worth checking in an unfamiliar CTF pcap. Exfiltration and command and control traffic both love hiding inside DNS queries, because DNS is rarely blocked outbound the way other traffic might be, and a query to a strange or oddly long subdomain is a classic tell. On a home network, DNS traffic existing is not itself a red flag; your router does this constantly, every time anything on your network resolves a name to an address. What's worth noticing instead is the destination and the pattern: is this resolving somewhere expected, at a normal frequency, or is something on your network quietly asking about domains you've never heard of, over and over, at odd hours.

## 9. Look at the ping you sent

Filter to `icmp`. You'll see your `ping google.com` from step 4 laid out as pairs: an echo request going out, an echo reply coming back, one pair per ping. This is the simplest exchange in the whole capture, which makes it a good one to read first. Click a request, and the Info column on its reply confirms the round trip completed.

ICMP is the network's way of shouting and listening for the echo. In a CTF, a flood of echo requests with no replies, or replies from somewhere you didn't ping, can be a sign of host discovery or a tunneling trick that hides data inside ping packets. On a home network, a device firing off constant pings to an outside address it has no reason to contact is worth a second look.

## 10. Drill into the IP and TCP layers of any packet

Click any TCP packet. Expand "Internet Protocol Version 4." Source and Destination Address are spelled out. Expand "Transmission Control Protocol" underneath it. Source and Destination Port are spelled out there too.

![A TCP packet with the IPv4 and TCP layers expanded, showing source and destination addresses and ports](screenshots/wireshark-step09-tcp-ip-layers-sanitized.png)

This pairing, an address plus a port, is the addressing scheme for essentially everything you'll ever look at in this tool. The IP address gets a packet to the right machine. The port gets it to the right service running on that machine. Port 443 almost always means HTTPS. Port 22 almost always means SSH. Learning to glance at a port number and immediately know what's probably happening is a skill that pays off in both directions: reading a CTF pcap faster, and noticing when something on your own network is talking on a port that has no business being open.

## 11. Follow a TCP stream

Filter to `http`. Find the row where Info shows something like `GET / HTTP/1.1`, your browser asking neverssl for its page. Right click that row, hover over Follow, click TCP Stream.

A new window opens with the entire conversation laid out in plain, readable text: what your browser sent, what the server sent back, usually color coded by direction.

![A Follow TCP Stream window showing the full plaintext HTTP request and response, color coded by direction](screenshots/wireshark-step10-follow-tcp-stream-http-sanitized.png)

This is usually the fastest way to pull a flag, a credential, or any other readable payload out of unencrypted traffic in a CTF challenge. Wireshark reassembles the whole back and forth for you; no manual piecing together of individual packets required. In a challenge this is where you'd scan the readable text for a login POST carrying a username and password, an API token in a header, or a `flag{...}` string sitting in a response body. On a home network, this same feature is the entire argument for HTTPS existing in the first place. Anything traveling over plain HTTP is sitting on the wire exactly like this, fully readable, for any other device sharing that network to pick up. Close the window when you're done. It doesn't affect your capture.

## 12. Compare it against HTTPS

Filter to `tls.handshake.type == 1` to isolate Client Hello packets, the opening move of an HTTPS handshake. Click one, expand the layers the same way you did in step 10, then expand "Transport Layer Security."

You'll see negotiation: cipher suites, extensions, a server name, but no readable page content anywhere in the packet.

![A TLS Client Hello packet with the handshake layer expanded, showing negotiation details but no readable page content](screenshots/wireshark-step11-compare-to-https-sanitized.png)

Put this next to the stream you followed in step 11 and you're looking at the whole lesson at once. Same job, fetching a web page, completely different level of visibility to anyone watching the wire. One is a postcard. The other is a sealed envelope. Note the one gap in that seal: the server name itself does travel in plaintext inside the Client Hello, even over an encrypted connection. That's how the server knows which certificate to hand back before encryption even starts. It's a small, well known exception, and one reason network monitoring tools can still tell which sites you're visiting even when the content itself stays hidden.

## 13. Stage a suspicious traffic example

Don't scan anything you don't own. Scanning your own router is fine; it's your equipment, on your own network, and nobody else's problem. Find its address first:

```
ipconfig
```

Note the Default Gateway line. Start a fresh capture, then in a separate terminal:

```
nmap -p 1-100 [your router's IP]
```

Stop the capture once it finishes. Filter to:

```
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

This isolates SYN packets, the opening knock of any TCP connection attempt. A normal connection sends one. A scan sends dozens, aimed at the same destination, across sequential ports, all within milliseconds of each other.

![A filtered list of SYN packets from one source hitting many sequential ports on the same destination within milliseconds](screenshots/wireshark-step12-suspicious-traffic-example-sanitized.png)

That repetition, one source, many ports, tight timestamps, is the actual visual signature of a scan. It's also exactly what you'd look for if you ever suspected a device on your own network was being probed from outside, or if you were reviewing a pcap in a CTF and needed to prove reconnaissance activity happened before an exploit. Once you've seen this pattern once, it's unmistakable every time after.

---

## A couple of things that will trip you up

**Your VPN or encrypted DNS resolver will make your capture look wrong, not broken.** If you're running something like a VPN client or an encrypted DNS resolver and your capture looks unusually quiet, DNS not resolving the way you'd expect, fewer background connections than normal, that's the tool doing its job, not Wireshark failing. Both are genuinely good things to run day to day. Neither will show you what's actually happening on the wire while active. Turn them off temporarily if you need a clean capture to learn from, then turn them back on.

**Ping's summary line is not the last word.** `ping` reporting 0 packets received doesn't always mean nothing came back. Cross check with an `icmp` filter in Wireshark before trusting the summary; ping's own accounting and what actually crossed the wire aren't guaranteed to agree, especially through certain firewalls or VPN configurations that can quietly eat the reply.

---

That's the full loop: capture, filter, read a layer, follow a stream, compare encrypted against plaintext, recognize a scan pattern. The same handful of moves apply whether you're working through a CTF pcap or reviewing traffic on your own network.
