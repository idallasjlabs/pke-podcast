# Episode 6: Network Fundamentals and Architecture

[HOST]: Welcome back to CPA ISC Prep. I'm your host, and Professor Matilda Reyes is back with us. Matilda, last episode we talked infrastructure — servers, storage, the software stack, cloud computing. Today we're going up a level, right?

[EXPERT]: Exactly. [laughs] Infrastructure gives us the "what" — what hardware, what software layers exist. Today we're answering the "how" — how does all of that actually communicate? This is Gleim Study Unit 2.2, and it's the network episode.

[HOST]: I love the way you framed this before we started recording — something like, "what invisible journey does a click take?"

[EXPERT]: Right! Think about it. You click a button on a website. That click has to travel from your device, through however many networks, to a server somewhere, get processed, and a response has to travel all the way back — and this all happens in a fraction of a second. The CPA exam wants you to understand the structure behind that journey, and the classic framework for that structure is the OSI model.

[HOST]: OSI — walk us through it.

[EXPERT]: OSI stands for Open Systems Interconnection. It's a conceptual framework — not something you can point to physically — that describes how data moves through a network in seven distinct layers. [pauses] And I do mean seven — this is one of those "memorize the list" moments for the exam. Bottom to top: Physical, Data Link, Network, Transport, Session, Presentation, and Application.

[HOST]: Seven layers. Is there a trick to remembering the order?

[EXPERT]: The classic one is "Please Do Not Throw Sausage Pizza Away" — Physical, Data Link, Network, Transport, Session, Presentation, Application. Silly, but it works. [laughs] Let's go through what each layer actually does, because the exam doesn't just want the list — it wants you to match a described function to its layer.

[HOST]: Let's do it, starting at the bottom.

[EXPERT]: Layer 1, Physical — this is the raw transmission of bits over physical media. Cables, radio signals, the actual electrical or optical signal. Layer 2, Data Link — this handles node-to-node data transfer and error detection, and it's where Media Access Control addresses, or MAC addresses, live. Every network device has a unique MAC address baked into its hardware.

[HOST]: Okay, physical wires and hardware addresses. What's layer 3?

[EXPERT]: Layer 3, Network — this is where routing and logical addressing happen. This is where IP addresses live — the addresses that let data find its way across different networks, not just within one local segment. [pauses] Layer 4, Transport — this manages end-to-end communication. You've got TCP, which guarantees reliable, ordered delivery, and UDP, which is faster but doesn't guarantee delivery. Think of TCP like a certified letter with a return receipt, and UDP like shouting something across a room — fast, but no confirmation it was heard.

[HOST]: That's a great analogy. What about the top three?

[EXPERT]: Layer 5, Session — manages the session, or ongoing conversation, between two devices — starting it, maintaining it, ending it. Layer 6, Presentation — handles formatting, translation, and often encryption of data so it's usable by the application layer. Layer 7, Application — this is the layer applications actually use to access network services. This is not the application itself, by the way — it's the layer of the network stack that the application interfaces with.

[HOST]: Why does the exam care so much about which layer does what?

[EXPERT]: Because security controls map to specific layers, and that's a huge testing point. Firewalls typically operate at the Network and Transport layers, filtering based on IP addresses and ports. Encryption often happens at the Presentation layer. Application-layer attacks — like SQL injection or cross-site scripting — target the top layer, where the application itself is exposed. If you understand the layers, you understand where a given control or a given attack actually lives.

[HOST]: That makes so much more sense now. Let's shift to network types — LAN, WAN, VPN. I hear these terms constantly but I want the precise CPA definitions.

[EXPERT]: Happy to. A Local Area Network, or LAN, is a network confined to a small geographic area — think one building or one campus — typically owned and managed entirely by one organization. Your office network is a LAN. [pauses] A Wide Area Network, or WAN, spans a large geographic area, often connecting multiple LANs across cities, states, or even countries. A company with offices in Dallas and Chicago connecting those two office networks together — that's a WAN, and it usually relies on third-party telecommunications carriers to provide that long-distance connectivity.

[HOST]: And VPN?

[EXPERT]: A Virtual Private Network, or VPN, is a secure, encrypted connection — think of it as a protected tunnel — created over a public network, usually the internet, that lets a remote user access a private network as if they were physically plugged into it. [pauses] Here's the exam distinction: LAN and WAN describe the physical or logical scope of a network. VPN describes a security mechanism for accessing a network remotely. A remote employee working from home uses a VPN to securely reach into the company's LAN or WAN.

[HOST]: Got it — LAN is small and local, WAN connects LANs over distance, VPN is the secure tunnel for remote access. Is there a control angle here the exam likes to test?

[EXPERT]: Yes, and it's subtle. Because a WAN often relies on third-party carriers and public infrastructure to connect distant locations, the data traveling across it may pass through networks the organization doesn't control at all. That's exactly why VPNs exist — to add encryption and authentication on top of a connection that might otherwise traverse untrusted infrastructure. [pauses] The exam sometimes presents a scenario where a company has multiple branch offices and asks what technology best secures the traffic between them over the public internet. The answer is almost always a VPN — specifically what's called a site-to-site VPN, connecting two networks rather than a single remote user. Don't confuse that with a remote-access VPN, which is a single user connecting into a network, like an employee working from home.

[HOST]: So there's actually two flavors of VPN — site-to-site and remote-access.

[EXPERT]: Right, and the exam can be that specific. Site-to-site connects two networks — like two office locations — to each other over the internet, encrypted the whole way. Remote-access connects one individual device to a network. Same underlying technology, different use case.

[HOST]: Good distinction. Now let's talk about the devices that actually protect these networks. Firewalls, IDS, IPS — this feels like a place candidates get tripped up.

[EXPERT]: It's one of the most commonly missed distinctions on the exam, so let's be precise. [pauses] A firewall is a device or software that monitors and controls incoming and outgoing network traffic based on predetermined security rules. Think of it as a gatekeeper — a barrier between a trusted network, like your internal LAN, and an untrusted network, like the public internet.

[HOST]: Okay, firewall is the gatekeeper. What about IDS?

[EXPERT]: An Intrusion Detection System, or IDS, monitors network traffic for suspicious activity and alerts administrators when it finds something. But here's the critical word — it's a detective control. It does not block anything. It watches, it flags, it alerts. Think of it like a security camera — it records and alerts you to a break-in, but it doesn't physically stop the intruder.

[HOST]: And an IPS does stop it?

[EXPERT]: Exactly — an Intrusion Prevention System, or IPS, monitors traffic just like an IDS, but it actively blocks or prevents detected threats in real time. It's a preventive control. [pauses] So here's your exam rule: IDS detects and alerts — passive. IPS detects and blocks — active. If a question describes traffic that was "flagged" or "an alert was generated" but nothing was stopped, that's an IDS. If the question says traffic was "blocked" or "prevented," that's an IPS.

[HOST]: Detect-and-alert versus detect-and-block. That's a clean distinction. Now, what about network segmentation? That's one of our learning objectives for today.

[EXPERT]: Segmentation is huge, and it ties everything together. Network segmentation means dividing a network into smaller, isolated segments — often using firewalls or VLANs, Virtual Local Area Networks, which are logically segmented networks within a physical network. [pauses] Here's why it matters: if your entire network is one flat, undivided space, an attacker who compromises any single device — say, someone's laptop through a phishing email — can potentially move laterally and reach your most critical systems, like a payment processing environment or the financial reporting system.

[HOST]: So segmentation puts up internal walls, not just a wall around the whole building.

[EXPERT]: That's a perfect way to put it. By isolating critical systems into their own segment, protected by their own firewall rules, you dramatically reduce the attack surface — meaning the number of ways an attacker could reach that critical system. Even if the general user segment gets compromised, the attacker still has to break through another boundary to reach the sensitive segment. It's defense in depth applied at the network level.

[HOST]: This feels very testable. Can we do an MCQ?

[EXPERT]: Let's go.

[HOST]: "A network device monitors incoming traffic, identifies a pattern matching a known attack signature, and automatically drops the malicious packets before they reach the internal network. This device is best described as: A) a firewall configured with default-deny rules, B) an intrusion detection system, C) an intrusion prevention system, D) a VPN concentrator."

[EXPERT]: Let's eliminate. [pauses] Option B, intrusion detection system — an IDS would identify that pattern and alert someone, but the question specifically says the packets were automatically dropped — actively blocked. That's not what an IDS does. Eliminate. Option D, a VPN concentrator — that's a device that manages VPN connections; it has nothing to do with detecting attack signatures. Eliminate. [pauses] Now, between A and C — this is trickier. A traditional firewall filters based on rules like IP address and port, not by matching attack signatures. The key phrase here is "identifies a pattern matching a known attack signature" — that's signature-based detection, which is the hallmark of an intrusion prevention system that then actively blocks the traffic. The answer is C.

[HOST]: That was a tougher one — firewall versus IPS.

[EXPERT]: It is, and that's exactly the level of nuance the exam tests at the higher end. The giveaway is "known attack signature" combined with "automatically drops" — that's IPS behavior specifically. [pauses] One more, quicker one. "Which OSI layer is responsible for logical addressing and routing of data between different networks?" A) Physical, B) Data Link, C) Network, D) Transport.

[HOST]: That's the Network layer — C.

[EXPERT]: Exactly right! [laughs] IP addresses and routing — that's Layer 3, the Network layer, textbook definition.

[HOST]: Great practice. As we wrap up, what are the must-knows from today?

[EXPERT]: Three things. First: know the seven OSI layers in order, and understand that security controls map to specific layers — firewalls at Network/Transport, encryption at Presentation, application attacks at Application. Second: LANs are small and local, WANs connect LANs across distance, and VPNs provide secure remote access — three different concepts, don't conflate them. Third: firewalls control traffic based on rules, IDS detects and alerts, IPS detects and blocks — and network segmentation limits how far a breach can spread by isolating critical systems.

[HOST]: Perfect. What's next?

[EXPERT]: Episode 7 is cloud service and deployment models — Infrastructure as a Service, Platform as a Service, Software as a Service, and the different flavors of cloud deployment: public, private, hybrid, community. We'll also build out that shared responsibility model I keep teasing. That's Gleim Study Unit 2.3.

[HOST]: Looking forward to it. Homework for our listeners?

[EXPERT]: Hit the Gleim MCQs for Study Unit 2.2. Focus on three things: matching network functions to the correct OSI layer, distinguishing LAN, WAN, and VPN by use case, and — this is the big one — nailing the difference between IDS and IPS. If a question mentions blocking versus merely alerting, you should immediately know which one it's describing.

[HOST]: Great advice. Listeners, the show notes have links to NIST's guidance on firewalls and intrusion detection and prevention systems, plus a full comparison table in the cheat sheet. Until next time — remember, detect and alert is IDS, detect and block is IPS. See you in Episode 7!

[EXPERT]: See you then! [laughs]
