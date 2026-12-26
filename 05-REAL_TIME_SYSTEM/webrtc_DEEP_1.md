WebRTC Connection Establishment --- Simple Notes
These notes follow our discussion and explain the complete flow in
simple language.

Names in the diagram: Hitesh = Ankit (the caller in your notes).
Shubham = Raj (the person receiving the call).

1. First, understand the diagram
```mermaid
flowchart TB
    subgraph SIGNALING["Signaling process — messages used to set up the call"]
        H["Hitesh / Ankit's browser"]
        S["Signaling server<br/>(WebSocket, Firebase Realtime, etc.)"]
        R["Shubham / Raj's browser"]

        H -- "1. SDP offer" --> S
        S -- "2. Forward offer" --> R
        R -- "3. SDP answer" --> S
        S -- "4. Forward answer" --> H

        H -- "5. ICE candidates" --> S
        S -- "6. Forward ICE candidates" --> R
        R -- "7. ICE candidates" --> S
        S -- "8. Forward ICE candidates" --> H
    end

    H <-- "9. Selected network route / media connection" --> R
    H -. "Setup messages" .-> S
    R -. "Setup messages" .-> S
```
How to read it: The signaling server is in the middle only to pass
setup messages between the two browsers. The actual audio/video can then
travel directly between the browsers if a direct route works. If it does
not, the media can travel through a TURN relay.

The diagram is a simplified view. In a real WebRTC call, ICE candidate
gathering and exchange can overlap with the SDP offer/answer exchange.
Candidates may be sent one by one as they become available. The diagram
shows the main ideas in an easy order.
2. What are we trying to achieve?
Imagine two people:
- Hitesh opens a video-call application in Chrome.
- Shubham opens the same application in Edge.
- They want to talk using audio and video.
WebRTC allows browsers to exchange real-time audio, video, and data.
Before media can flow, the browsers need to agree on the media details
and find a network route that works.

There are two separate jobs:
1. Signaling: exchange the information needed to set up the call.
2. Connectivity: find and test a route between the two browsers.
Do not confuse the signaling server with the media route. The signaling
server passes setup messages; it does not automatically carry the
audio/video.
3. Step-by-step connection flow
Step 1 --- Hitesh creates an SDP offer
Hitesh's browser creates an SDP offer and sends it to the signaling
server.

SDP means Session Description Protocol. Think of SDP as a
description or proposal for the call. It is not the actual audio or
video.

The offer can describe things such as:
- Whether Hitesh wants to send audio, video, or both.
- Which audio and video codecs his browser supports.
- Media details such as formats and capabilities.
- How the media connection is secured.
- ICE-related information used during connection setup.
Simple example: Hitesh is saying, "I want to have an audio/video
call. These are the media formats and capabilities my browser can use."
Step 2 --- The signaling server forwards the offer
The signaling server receives Hitesh's offer and forwards it to Shubham.

The server is acting like a messenger. It does not decide which codec is
best and it does not itself create the browser-to-browser media
connection.
Step 3 --- Shubham's browser checks the offer and creates an SDP answer
Shubham's browser receives the offer. It checks the proposed media
settings against what its own browser supports.

It then creates an SDP answer. The answer describes the media
configuration Shubham can accept.

For example:
- Hitesh supports video codecs VP8 and H.264.
- Shubham supports VP8 and H.264.
- They can agree to use one compatible option, such as VP8.
The answer is not simply "yes, I accept everything." It describes the
compatible settings for the session.
Step 4 --- The answer goes back to Hitesh
Shubham sends the SDP answer to the signaling server. The signaling
server forwards it to Hitesh.

Now both browsers have exchanged their session descriptions and know the
agreed media settings.

Important: SDP negotiation does not by itself prove that a working
network path exists. The browsers still need ICE to find and test a
route.
4. What is a codec?
A codec is a method (implemented in software and sometimes accelerated
by hardware) used to encode and decode audio or video. In real-time
calls, codecs commonly compress media so it takes less data to send over
the network.

Think about a video:
1. Your camera captures video.
2. The browser encodes/compresses it using a video codec.
3. The encoded data is sent over the network.
4. The other browser decodes it.
5. The other person's screen displays the video.
Audio follows the same general idea.

Common WebRTC codecs include:
  Codec                   Used for                Simple description
  Opus                    Audio                   Commonly used for
real-time voice and
audio

  VP8                     Video                   A video codec

  H.264                   Video                   Another widely used
video codec
VP9                     Video                   Another video codec
supported in many
WebRTC environments
MP3 and MP4 are not the same kind of thing:
- MP3 is an audio coding format commonly associated with the MP3
  codec.
- MP4 is a container. It can hold audio and video. For example, an
  MP4 file may contain H.264 video and AAC audio.
So do not say that MP4 itself is the video codec.
Does Chrome have to connect only to Chrome?
No. The important thing is WebRTC compatibility and compatible
media/network settings, not that both people use the same browser.

For example, one person can use Chrome and the other can use Edge or
Firefox. Their browsers negotiate compatible codecs and connection
settings. Different operating systems (Windows, Linux, macOS) do not
automatically prevent a call either.

If the two sides have no compatible media codec or cannot establish a
usable network path, the call may fail. In normal supported browser
combinations, common codec support makes compatibility practical.
5. What is an ICE candidate?
After the media settings are negotiated, the browsers need to discover
how they can reach each other over the network.

An ICE candidate is one possible way for a browser to be reached. It
contains connection information such as:
- IP address or hostname.
- Port number.
- Transport protocol, such as UDP or TCP.
- Candidate type, which indicates how that route was discovered.
Think of candidates as possible routes or addresses---not as identical
addresses that must be matched.

Each browser can gather more than one candidate. Common candidate types
are:
  Candidate type                      Meaning
  host                              A local network interface address
discovered by the browser's ICE
process

  srflx (server-reflexive)          A public-facing address/port
discovered with help from STUN
relay                             An address on a TURN server that
relays traffic
The browser sends its candidates through the signaling channel to the
other browser. The other browser adds those candidates to its ICE
process. Both sides do this.

One important correction: the browser does not simply say, "I want
to be an ICE candidate." It gathers possible network routes and shares
the candidate information.
How do the browsers choose a route?
They do not search for two candidates with exactly the same IP address.

Instead, ICE forms possible candidate pairs and performs connectivity
checks. The browsers send test packets to see which route pairs can
communicate. ICE then selects a working pair according to its rules and
priorities.

A direct route is preferred when it works. A relay route can be used
when direct connectivity cannot be established.
6. What is NAT, and what problem does it create?
NAT means Network Address Translation.

Imagine a home Wi-Fi network:
- Your laptop has a private IP address inside your home network.
- Your phone has another private IP address.
- Your Wi-Fi router has a public IP address that is visible to the
  internet.
The router translates traffic between the private addresses inside the
home and the public-facing address used on the internet. Multiple
devices can share the same public IP address.
Why can this cause a WebRTC problem?
A private IP address is normally meaningful only inside its local
network. Someone on the public internet cannot usually use that private
address to reach your laptop directly.

Also, NAT devices and firewalls maintain rules about incoming traffic.
An unsolicited incoming packet may be blocked or may not know which
device inside the network should receive it.

So, even if Hitesh knows his laptop's private IP address, that alone is
not enough for Shubham to reach him over the internet.

This is the NAT traversal problem that ICE is designed to handle.
7. What does a STUN server do?
STUN stands for Session Traversal Utilities for NAT.

A STUN server helps a browser discover the public-facing IP address and
port that the outside world sees for its network traffic.
Simple flow
1. Hitesh's browser sends a request to a STUN server.
2. The request travels out through Hitesh's router.
3. The STUN server sees the public-facing source IP address and port.
4. The STUN server replies with that observed address and port.
5. Hitesh's browser can use this information to create a
   server-reflexive (srflx) ICE candidate.
6. That candidate is shared with Shubham through the signaling server.
Shubham's browser can do the same.

Remember: STUN helps discover an address. It does not relay the
call's audio/video.
If STUN gives the public IP, why might the connection still fail?
Because knowing the public address is not the same as having a working
path.

The router or firewall may still block the incoming connection. Some NAT
behaviours also make direct peer-to-peer connectivity difficult. ICE
must test the candidate routes; it cannot assume that an address
discovered by STUN will work.
8. What happens inside a company network?
Now imagine Hitesh is using a company laptop.

The company may have:
- A strict firewall.
- Network rules that block unsolicited incoming traffic.
- Restrictions on certain ports or UDP traffic.
- NAT behaviour that makes direct peer-to-peer connectivity difficult.
Hitesh may still be able to browse websites because the company allows
approved outgoing connections. But that does not mean Shubham can open a
direct connection back to Hitesh's laptop.

For example:
1. Hitesh's browser asks STUN for the public-facing address.
2. STUN returns the address it observed.
3. ICE tries a direct connectivity check with Shubham.
4. A company firewall or NAT restriction may block that route.
5. The direct candidate pair fails its connectivity check.
The key point: STUN may work perfectly and still not make a direct
connection possible. STUN discovers an address; it does not open every
firewall or guarantee that packets can pass.
9. What does a TURN server do?
TURN stands for Traversal Using Relays around NAT.

A TURN server is a relay. If a direct connection cannot be established,
the browsers can send their media through the TURN server.
Simple flow
1. Hitesh's browser contacts the configured TURN server and requests a
   relay allocation.
2. TURN gives Hitesh a relay address and port.
3. Hitesh's browser gathers a relay ICE candidate.
4. Shubham's browser also gathers its candidates.
5. The browsers exchange candidates through the signaling server.
6. ICE tests the available candidate pairs.
7. If a relay candidate pair is selected, Hitesh sends media to the
   TURN relay, and TURN forwards it to Shubham. Media in the other
   direction is relayed too.
How does TURN know where to forward the data?
The TURN server manages relay allocations and permissions for connected
clients. The relay address is associated with the client that requested
it, and TURN uses its protocol state to forward permitted traffic to the
right peer.

Think of it like a temporary forwarding point:
- Hitesh has a relay allocation.
- Shubham has a relay allocation.
- The TURN server knows the allocations and permissions.
- It forwards packets between the permitted peers.
The signaling server is not doing this media forwarding. TURN is.
Why is TURN a fallback?
With a direct connection, media travels between the two peers. With
TURN, media takes an extra trip through a server.

That usually means:
- More bandwidth usage on the TURN server.
- More infrastructure cost.
- Potentially more latency.
So a direct route is generally preferred when it works. TURN is
essential when network restrictions prevent a usable direct route.

Important detail: ICE gathers and tests candidates. TURN relay
candidates can be gathered before the browser knows whether direct
routes will fail. It is not necessarily a separate step that starts only
after every direct attempt has finished.
10. What is ICE? Is it another server?
ICE means Interactive Connectivity Establishment.

ICE is the overall connectivity process/framework used by WebRTC to find
and test a working network route.

Remember the difference:
- ICE = the process that coordinates connectivity checks and route
  selection.
- ICE candidates = the possible routes gathered by that process.
- STUN = helps discover the public-facing address.
- TURN = provides a relay route when direct connectivity is not
  possible.
- Signaling server = carries the offer, answer, and candidate
  messages between users.
Do we need to build an ICE server?
No. The browser has an ICE implementation built in. In your application
code, you normally create an RTCPeerConnection and provide the
STUN/TURN server configuration in its iceServers option.

You still need to provide or use:
1. A signaling channel/server so the browsers can exchange SDP and ICE
   candidates.
2. STUN and/or TURN server details for the browser's ICE process.
You do not build a separate server called an "ICE server" to coordinate
the browser's ICE checks.
11. Signaling server vs STUN vs TURN vs ICE
  Name                    Main responsibility     Carries the call's
media?
  Signaling server        Passes SDP              Normally no
offers/answers and ICE
candidates between
peers                   

  STUN server             Helps discover the      No
public-facing
address/port            

  TURN server             Relays packets between  Yes
peers when a relay
route is selected       
ICE process             Gathers candidates,     It coordinates; it is
tests candidate pairs,  not itself a media
and selects a route     server
This is the most important comparison to remember.
12. What if a third person joins the call?
Suppose Hitesh and Shubham are already connected, and Priya joins.

In a simple mesh design, each participant makes a peer connection
with the other participants:
- Hitesh ↔ Shubham
- Hitesh ↔ Priya
- Shubham ↔ Priya
Each pair has its own WebRTC negotiation and connectivity process.

This can become expensive as the number of participants grows because
each participant may need to upload media to multiple other
participants.

For larger group calls, applications commonly use a media server
architecture such as an SFU. Each participant sends media to the
SFU, and the SFU forwards selected streams to other participants. The
application chooses the architecture; WebRTC itself does not force every
group call to use mesh.
13. Who decides whether a new participant is allowed?
This is application logic, not a special feature of SDP or ICE.

For example, in a meeting:
1. Priya clicks "Join".
2. The application sends a join request through its backend/signaling
   system.
3. The host sees the request.
4. The host accepts or rejects it.
5. If accepted, the application allows the WebRTC signaling process to
   continue.
6. If rejected, the application does not proceed with setting up that
   participant's call.
The meeting application controls admission. WebRTC provides the
communication technology after the application allows the participant to
join.
14. Complete flow --- quick revision
Keep this sequence in mind:
1. Hitesh creates an SDP offer. It describes the proposed
   audio/video session and supported media settings.
2. Signaling server forwards the offer to Shubham.
3. Shubham's browser checks the offer and creates an SDP answer
   with compatible settings.
4. Signaling server forwards the answer to Hitesh.
5. Both browsers gather ICE candidates. These can include local
   (host), STUN-discovered (srflx), and TURN relay (relay)
   candidates.
6. Candidates are exchanged through the signaling server. They can
   be sent one by one as they become available.
7. ICE tests candidate pairs to find a route that works.
8. A working route is selected. It may be direct or may use TURN.
9. Audio/video/data can flow using the established WebRTC
   connection.
One-line memory trick
- SDP: What kind of call and media settings can we use?
- Codec: How will audio/video be encoded and decoded?
- ICE candidate: What possible network route can reach me?
- STUN: What public-facing address and port does the outside world
  see?
- TURN: Can you relay my traffic if a direct route does not work?
- ICE: Gather routes, test them, and select a working one.
- Signaling: Carry setup messages between the two browsers.
15. Small technical points to remember
- SDP is a description, not the audio/video itself.
- ICE candidates are not necessarily just public and private IP
  addresses; they describe possible connection routes and include
  details such as address, port, and transport.
- Browsers gather local candidates through their ICE implementation.
  Applications do not normally read a device's private IP address
  themselves.
- Modern browsers may hide local IP addresses from web pages using
  mDNS hostnames for privacy.
- A STUN-discovered public address does not guarantee that a
  peer-to-peer connection will work.
- TURN is a relay service; it does not decide who is allowed into a
  meeting.
- The signaling server is separate from the media path. It may still
  be needed for later signaling tasks such as renegotiation or
  exchanging additional candidates.
- The browser handles ICE gathering and connectivity checks, but the
  application must configure ICE servers and implement signaling.
References
These official or standards-based resources were used to verify the
technical details and provide further reading:
- MDN --- Introduction to WebRTC
  protocols
- MDN --- WebRTC
  connectivity
- MDN --- Signaling and video
  calling
- WebRTC.org --- Getting started with peer
  connections
- RFC 8835 --- Transports for
  WebRTC