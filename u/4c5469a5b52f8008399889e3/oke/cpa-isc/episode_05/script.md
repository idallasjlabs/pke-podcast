# Episode 5: IT Infrastructure — Hardware, Software, and Cloud Computing

[HOST]: Welcome back to CPA ISC Prep, the podcast that's your study companion for the Information Systems and Controls section of the CPA exam. I'm your host, and joining me again is Professor Matilda Reyes, a CPA and former Big Four audit manager with fifteen years of experience, who now spends her time helping candidates conquer the ISC section. Matilda, welcome back.

[EXPERT]: Great to be back! [laughs] Last time, we wrapped up our first series by talking through Enterprise Resource Planning systems — how ERP ties together procurement, HR, finance, all of it into one integrated system. Today we're starting a brand-new series, and it picks up exactly where that left off.

[HOST]: Right, because in Episode 4 we talked about how these business processes get automated and integrated. But we never really asked — where does all of that actually run?

[EXPERT]: Exactly the right question. [pauses] And that's our Episode 5 topic: IT infrastructure. Hardware, software, and increasingly, cloud computing. This is Gleim Study Unit 2.1, and it's foundational for everything else in this series, because we're about to spend the next three episodes talking about networks, cloud models, and disaster recovery — and none of that makes sense until you understand what infrastructure actually is.

[HOST]: Okay, let's start basic. When we say "IT infrastructure," what exactly are we talking about?

[EXPERT]: IT infrastructure is the combined hardware, software, and network resources that provide the platform for an organization's applications and data. Think of it as everything underneath the applications people actually use. [pauses] Let's break it into layers, because the exam loves testing this in layers. At the bottom, you've got hardware — physical equipment. Then you've got a software stack sitting on top of that hardware. And then you've got networking connecting it all together, which we'll cover in depth next episode.

[HOST]: Let's start with hardware then. What's actually sitting in — or used to sit in — that server room?

[EXPERT]: Three main categories. First, servers — these are computers, physical or virtual, that provide a service to other computers. You've got application servers running the actual programs, database servers hosting the data, web servers serving up web pages, and file servers storing shared files. [pauses] Second, storage — this is where the data physically lives. You've got disk arrays, you've got Storage Area Networks, or SANs, which are dedicated networks providing high-performance, centralized block-level storage, and you've got Network-Attached Storage, or NAS, which is more like a shared file server accessible over a regular network. And third, networking equipment — routers and switches that move data between all these devices.

[HOST]: So servers, storage, and networking gear. That's the physical foundation. What about redundancy? I feel like that's a word that comes up a lot with storage.

[EXPERT]: Great catch, because it's exam-relevant. RAID — Redundant Array of Independent Disks — is a storage technology that spreads or duplicates data across multiple physical disks so that if one disk fails, data isn't lost. It's a core concept in infrastructure resilience, and it feeds directly into our disaster recovery conversation in Episode 8.

[HOST]: Got it. Now let's move up a layer — the software stack. You mentioned there's a specific order to this.

[EXPERT]: There is, and this is one of the most heavily tested concepts in Study Unit 2.1. Picture three layers stacked on top of the hardware. [pauses] At the bottom of the software stack is the operating system — the OS. Think Windows Server, Linux, things like that. The OS's job is to manage the hardware resources — memory, processing power, storage — and provide a platform for everything else to run on. Without an OS, that server hardware is just an expensive paperweight.

[HOST]: Okay, OS manages the hardware. What's next?

[EXPERT]: Middleware. And this is the layer candidates mix up constantly on the exam. Middleware is the "glue" — software that connects and enables communication between different applications, systems, or components. It doesn't run the hardware, and it's not the end-user application itself. It sits in between. [pauses] Common examples: message queues that pass data between systems, application servers that host business logic, or database connectivity layers that let a web application talk to a database. If a question describes software whose job is to "enable communication between two systems" or "connect the front end to the database," that's middleware, not an operating system.

[HOST]: That's a really specific trap. So if I see "connects" or "enables communication," think middleware — not OS.

[EXPERT]: Exactly. And at the top of the stack is application software — the programs end users actually interact with. Your ERP modules, your accounting software, custom-built applications. That's the layer people actually see and touch every day, but it's built on top of middleware, which is built on top of the operating system, which is built on top of the hardware.

[HOST]: Hardware, then OS, then middleware, then application software. Four layers, bottom to top.

[EXPERT]: You've got it. [pauses] Now here's where it gets interesting for the modern exam candidate — because that whole stack we just described? Organizations used to own every piece of it themselves. Today, more and more of it lives somewhere else entirely.

[HOST]: This is the cloud computing shift, right? Let's get into it. Why did companies start moving away from owning all their own hardware?

[EXPERT]: A few big drivers. First, it's a shift from capital expense — CapEx, meaning big upfront purchases of servers and equipment — to operating expense, OpEx, meaning you pay for what you use, typically as a monthly subscription. Second, scalability — if you own physical servers, you have to guess your peak capacity and buy for it. With cloud, you can scale up or down on demand. Third, maintenance burden — someone has to patch, cool, power, and physically secure that server room. And fourth, disaster recovery costs — maintaining a redundant data center for failover is expensive; cloud providers spread that cost across many customers.

[HOST]: Okay, so define cloud computing for us precisely, because I think people use the term loosely.

[EXPERT]: Cloud computing is the on-demand delivery of computing resources — servers, storage, databases, software — over the internet, typically from a third-party provider. [pauses] And here's the critical exam point: moving to the cloud does not mean the organization's control responsibilities disappear. They redistribute. The client no longer worries about the physical security of the data center — that's now the provider's job. But the client still has responsibilities: managing who has access to their data, configuring their environment securely, and understanding what the provider is and isn't responsible for. We're going to spend all of Episode 7 on exactly how that responsibility gets split — it's called the shared responsibility model.

[HOST]: Got it, we'll go deep on that next-next episode. For now, I want to ask about virtualization, because I know that's tied into all of this.

[EXPERT]: It absolutely is, and it's actually the technology that made cloud computing practical at scale. Virtualization is technology that creates a virtual — meaning software-based, not physical — version of a computing resource, most commonly a server. [pauses] Here's how it works: you have one physical server, but instead of running one operating system directly on it, you run a hypervisor.

[HOST]: What's a hypervisor doing exactly?

[EXPERT]: A hypervisor is software that creates and manages virtual machines by allocating a physical server's hardware resources — processing power, memory, storage — among them. So instead of one physical server running one workload, that same box can now run five, ten, twenty independent virtual machines, each with its own operating system and applications, completely isolated from each other.

[HOST]: And a virtual machine is just — what, a simulated computer?

[EXPERT]: Exactly — a software-based emulation of a physical computer, running its own OS and applications, but sharing the underlying physical hardware with other virtual machines. [pauses] There are two types of hypervisors worth knowing for the exam. A Type 1 hypervisor, sometimes called "bare-metal," runs directly on the physical hardware — no underlying operating system needed. A Type 2 hypervisor runs on top of a host operating system, like a program you'd install on your laptop. Type 1 is what you'd find in a data center or cloud environment because it's more efficient; Type 2 is more common for a developer testing something on their own machine.

[HOST]: So how does virtualization change IT asset management? That was one of our objectives for today.

[EXPERT]: This is a big one for auditors specifically. Before virtualization, IT asset management was simple in a sense — you had a one-to-one relationship between a physical box and a workload. You could walk into the server room and count your assets. [pauses] With virtualization, that one-to-one relationship breaks. One physical server might host twenty virtual machines, each running different applications, potentially for different departments or even different clients if we're talking about cloud providers. Asset inventories now have to track two layers — the physical hardware layer and the logical virtual machine layer — and they can drift out of sync if nobody's watching closely.

[HOST]: That sounds like it creates a control risk all by itself.

[EXPERT]: It does, and here's the specific risk the exam wants you to recognize: a single physical server failure, or a single hypervisor vulnerability, can now affect many virtual workloads simultaneously — workloads that might belong to different business units or even different organizations entirely in a multi-tenant cloud environment. [pauses] It also raises questions about who patches what. Who's responsible for patching the hypervisor? Usually the infrastructure owner — which, in the cloud, is the provider. Who patches the guest operating system running inside each virtual machine? That's often still the customer's job. Who patches the application itself? Also usually the customer. Change management and access controls all have to account for these layers separately.

[HOST]: Okay, let's put this into exam form. Can we walk through an MCQ?

[EXPERT]: Let's do it.

[HOST]: Here's one. "A company implements software that allows its web-based order entry application to communicate with its backend inventory database, translating requests between the two systems. This software is best classified as: A) an operating system, B) middleware, C) application software, D) a hypervisor."

[EXPERT]: Let's eliminate. [pauses] Option A, operating system — an OS manages hardware resources; it doesn't sit between two applications translating requests. Eliminate. Option C, application software — that's the layer the end user directly interacts with, like the order entry screen itself; this software is working behind the scenes between two systems, not something a user opens directly. Eliminate. Option D, a hypervisor — that creates and manages virtual machines; nothing in this question mentions virtual machines. Eliminate. That leaves B — middleware. This is a textbook middleware description: connecting and enabling communication between two different systems.

[HOST]: That's exactly the trap you flagged earlier — the "connects two systems" language pointing straight at middleware.

[EXPERT]: Every time. [pauses] Let me give you one more. "A company migrates its email server from an on-premises data center to a cloud-based Software as a Service email provider. Which of the following responsibilities transfers entirely to the cloud provider? A) Managing which employees have access to their own email accounts, B) Physical security and maintenance of the servers hosting the email application, C) Ensuring employees don't share passwords, D) Complying with the company's data retention policy."

[HOST]: I want to say B — the physical servers.

[EXPERT]: That's correct! [laughs] And notice why the others are wrong — access management, password practices, and data retention policy compliance all remain the customer's responsibility even after migrating to a fully managed cloud service. The provider takes over the physical infrastructure — the boxes, the data center, the cooling, the physical security guards — but the customer still owns how their people use the system and what data governance rules apply. That's the shared responsibility model in miniature, and we're going to build that out fully in Episode 7.

[HOST]: This is such a good preview. Alright, as we wrap up — what are the absolute must-knows from today?

[EXPERT]: Three things. First: IT infrastructure has layers — hardware at the bottom, then the operating system, then middleware, then application software on top. Know what each layer does, especially the difference between OS and middleware. Second: the shift to cloud computing changes who owns which control responsibilities — it doesn't eliminate the client's responsibilities, it redistributes them. Third: virtualization, powered by hypervisors, decouples physical hardware from logical virtual machines, which means asset management and patching now have to track two layers instead of one.

[HOST]: Perfect summary. What's coming in Episode 6?

[EXPERT]: Episode 6 is all about networks — the OSI model, the difference between LANs, WANs, and VPNs, and network security devices like firewalls and intrusion detection and prevention systems. It maps to Gleim Study Unit 2.2. If today was about what infrastructure exists, next episode is about how it all talks to each other.

[HOST]: Can't wait. Matilda, homework for our listeners?

[EXPERT]: Open up Gleim and work through the Study Unit 2.1 MCQs. Focus on three themes: distinguishing operating system, middleware, and application software; identifying which control responsibilities shift to a cloud provider versus which stay with the client; and understanding how virtualization and hypervisors affect asset management. Nail those three, and you've got a solid foundation for the rest of this series.

[HOST]: Great advice. And listeners, check the show notes for links to NIST's official cloud computing and virtualization guidance, plus the cheat sheet with all of today's comparison tables. Until next time — remember, the cloud didn't remove your control responsibilities, it just moved some of them. See you in Episode 6!

[EXPERT]: See you then! [laughs]
