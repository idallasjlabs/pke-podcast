# Episode 7: Cloud Service and Deployment Models

[HOST]: Welcome back to CPA ISC Prep. I'm your host, and Professor Matilda Reyes is here again. Matilda, I feel like we've been building to this episode for two weeks now.

[EXPERT]: [laughs] We really have! Back in Episode 5, I kept saying "we'll get to the shared responsibility model in Episode 7" — well, here we are. Today we're going deep on cloud service models and deployment models. This is Gleim Study Unit 2.3, and it's technically a reinforcement episode — meaning we're not introducing cloud computing for the first time, we're taking the basic definition from Episode 5 and getting much more precise about it.

[HOST]: I like how you framed the hook for today — "whose fault is it when the cloud breaks?"

[EXPERT]: That's really the exam's favorite question in this unit. Cloud computing gets marketed as "someone else handles it for you." And that's true — to a point. But the CPA exam wants you to know exactly where "someone else's job" ends and "still your job" begins. That's the whole game in Study Unit 2.3.

[HOST]: Let's start with the three service models. I hear IaaS, PaaS, SaaS thrown around constantly. Break them down for us.

[EXPERT]: Happy to, and I want to give you an analogy first because it makes this stick. [pauses] Infrastructure as a Service, or IaaS, is like renting an empty plot of land that already has electricity and water hooked up. The provider gives you the fundamental infrastructure — virtualized servers, storage, networking — but you build everything on top of that yourself. You install your own operating system, your own middleware, your own applications, and of course, your data is yours.

[HOST]: So with IaaS, the customer is still doing a lot of the technical heavy lifting.

[EXPERT]: Exactly. Now, Platform as a Service, or PaaS, is like renting a fully built house — walls, roof, plumbing all done — but you still bring your own furniture. The provider supplies the infrastructure AND the operating system and runtime environment. The customer just deploys and manages their own applications and data on top of that platform. You're not patching the OS anymore — the provider does that.

[HOST]: And SaaS?

[EXPERT]: Software as a Service, or SaaS, is like checking into a fully furnished, fully serviced hotel room. The provider supplies the entire stack — infrastructure, operating system, and the application itself. As the customer, you just use the software. Think web-based email, or a cloud accounting platform. Your job is managing your data and who has access to it — that's it.

[HOST]: So as we move from IaaS to PaaS to SaaS, more responsibility shifts to the provider?

[EXPERT]: Precisely — and that's the pattern to memorize. IaaS, most customer responsibility. PaaS, middle ground. SaaS, least customer responsibility, but — and this is critical for the exam — never zero. Even under SaaS, the customer is always responsible for their own data and for managing who has access to it. The exam loves to trap candidates who think SaaS means "the provider handles everything."

[HOST]: That's a really important nuance. Now let's talk deployment models — public, private, hybrid, community. These sound similar to the service models but they're a different axis, right?

[EXPERT]: Totally different axis, good distinction to make explicit. Service models — IaaS, PaaS, SaaS — describe WHAT the provider delivers. Deployment models describe WHO owns the infrastructure and WHO shares it. [pauses] Public cloud: infrastructure owned and operated by a third-party provider, shared across multiple customers — this is called multi-tenant — and accessible over the public internet. This is what most people picture when they hear "the cloud."

[HOST]: Okay, public cloud is shared. What's private cloud?

[EXPERT]: Private cloud is infrastructure dedicated to a single organization. Now here's a nuance the exam tests — private cloud can still be hosted by a third party. The key isn't who owns the physical hardware, it's whether that infrastructure is dedicated to just your organization, with no sharing of the underlying hardware with anyone else.

[HOST]: So private doesn't necessarily mean "in our own building"?

[EXPERT]: Correct — it means dedicated, not necessarily on-premises. [pauses] Hybrid cloud is a combination of public and private, with orchestration allowing data and applications to move between them. A common use case: keep sensitive financial data in a private cloud, but burst into public cloud capacity during high-demand periods, like month-end close processing.

[HOST]: That's a great real-world example. And community cloud?

[EXPERT]: Community cloud is infrastructure shared by several organizations that have common concerns — often regulatory requirements or industry-specific needs. Think a group of healthcare organizations sharing cloud infrastructure built specifically to meet healthcare data regulations, or a group of government agencies sharing infrastructure built to a common compliance standard. It's not open to the general public like public cloud is, but it's also not dedicated to just one organization like private cloud is.

[HOST]: I can see candidates confusing private and community cloud.

[EXPERT]: They do, constantly. Here's the cleanest way to separate them: private cloud = one organization, dedicated infrastructure. Community cloud = multiple organizations with something in common, shared infrastructure, but restricted to that group — not the general public. Public cloud = open to any customer, fully shared. Hybrid = a mix of public and private.

[HOST]: Great, now let's get into the shared responsibility model itself. This feels like the heart of today's episode.

[EXPERT]: It is. The shared responsibility model is a framework defining which security and control responsibilities belong to the cloud provider versus the customer — and critically, that split shifts depending on which service model you're using. [pauses] But there's a universal rule that holds true across IaaS, PaaS, and SaaS, and I want you to memorize this exact phrasing because it shows up in real exam language: the provider is responsible for "security OF the cloud" — meaning the physical infrastructure, the data centers, the host virtualization layer, and increasingly more of the platform as you move toward SaaS. The customer is always responsible for "security IN the cloud" — meaning their data, their access management, and their configuration choices.

[HOST]: Security OF the cloud versus security IN the cloud. That's a clean way to remember it.

[EXPERT]: It really is, and it holds regardless of service model. Under IaaS, the customer has more "IN the cloud" responsibility because they're managing the OS and applications too. Under SaaS, the customer's "IN the cloud" responsibility shrinks down to just data and access — but it never disappears entirely.

[HOST]: Let's talk about multi-tenant environments specifically, since that was one of our objectives today.

[EXPERT]: Multi-tenancy — meaning multiple customers sharing the same underlying physical infrastructure — introduces some unique control considerations. First, there's the "noisy neighbor" problem — one tenant's heavy resource usage could degrade performance for other tenants on the same physical hardware, even though logically they're supposed to be isolated. Second, and more control-relevant for the exam, there's data isolation and segregation — the provider has to guarantee that one customer's data and workloads are never accessible to another customer, even though they're running on shared infrastructure.

[HOST]: How does an auditor actually get comfortable that a provider is doing that correctly? They can't just walk into the cloud provider's data center and check.

[EXPERT]: Great question, and this connects to something we'll cover in much more depth later in the series — Study Unit 5, on Service Organization Control reports, or SOC reports. In short, when a company relies on a cloud provider, and the auditor needs assurance over controls the auditor can't directly test at the client, they often rely on an independent report — a SOC report — on the provider's own controls. For now, just know that this is exactly why SOC reports exist: because the shared responsibility model means some controls now live entirely outside the client's four walls.

[HOST]: That's such a good connection forward. Let's practice this with an MCQ.

[EXPERT]: Let's do it.

[HOST]: "A company contracts with a cloud provider that supplies virtualized servers and storage, but the company installs and maintains its own operating system, database software, and custom applications on top of that infrastructure. This is an example of: A) Software as a Service, B) Platform as a Service, C) Infrastructure as a Service, D) a community cloud deployment."

[EXPERT]: Let's eliminate. [pauses] Option A, Software as a Service — that would mean the provider supplies the entire application; this company is installing its own applications, so eliminate. Option B, Platform as a Service — that would mean the provider also supplies the operating system; this scenario explicitly says the company installs its own OS, so eliminate. Option D, community cloud — that's a deployment model, not a service model, and the question is asking about what's being supplied, not who's sharing infrastructure. Eliminate. That leaves C — Infrastructure as a Service. The provider gave them the raw virtualized infrastructure; everything above that, the customer built themselves.

[HOST]: Clean elimination. Let's do the responsibility one.

[EXPERT]: "A company uses a Software as a Service provider for its email system. An employee's email account is compromised because the employee reused a weak, easily guessed password across multiple websites. Under the shared responsibility model, this control failure is most likely attributable to: A) the cloud provider's failure to secure its data centers, B) the cloud provider's failure to maintain the application, C) the customer's failure to enforce access management policies, D) a failure of the underlying hypervisor."

[HOST]: I'm going with C — that sounds like an access management issue on the customer's side.

[EXPERT]: Exactly right! [laughs] The provider secured the data center, maintained the application, and the hypervisor is functioning fine — none of that failed. What failed is password policy and access management, which under the "security IN the cloud" principle, is always the customer's job, no matter how far up the service model stack you go. This is the classic SaaS-responsibility trap — people assume SaaS means the provider owns everything, and this question proves that's not true.

[HOST]: That's such a clear illustration. Before we wrap, I want to ask about one more wrinkle — what happens when a company uses multiple cloud providers, or a cloud provider that itself relies on another vendor?

[EXPERT]: Good instinct, because that's a real-world complication the exam does touch on at a conceptual level. It's sometimes called a subservice organization arrangement — where the cloud provider you contracted with actually outsources part of its own infrastructure to another vendor. For example, a SaaS provider might build its application on top of a major public cloud IaaS platform. [pauses] From the customer's perspective, the shared responsibility model doesn't change — the customer still only deals directly with the SaaS provider. But from an audit perspective, it means there can be a chain of responsibility: the SaaS provider's own controls, plus the underlying IaaS provider's controls, both need some form of assurance. This is exactly the kind of layered vendor relationship that a SOC report needs to address, and it's part of why Study Unit 5 on SOC engagements exists as its own dedicated block of material later in this series.

[HOST]: So responsibility can actually nest, provider within provider.

[EXPERT]: Exactly — and the exam wants you to recognize that just because a company outsources to the cloud doesn't mean there's only one other party to think about. There can be several layers, and the customer's own due diligence responsibility — vetting who their provider relies on — is itself part of "security IN the cloud."

[HOST]: That's a great addition. Okay, now let's wrap up. What are the must-knows from today?

[EXPERT]: Three things. First: IaaS, PaaS, and SaaS represent increasing provider responsibility as you move up the stack, but customer responsibility for data and access never fully disappears. Second: public, private, hybrid, and community cloud differ by ownership and who shares the infrastructure — don't confuse private, which is dedicated to one organization, with community, which is shared among organizations with common concerns. Third: the shared responsibility model boils down to "security OF the cloud" is the provider's job, "security IN the cloud" is always the customer's job.

[HOST]: Perfect. What's coming in Episode 8?

[EXPERT]: Episode 8 wraps up this series with business continuity and disaster recovery planning. We'll cover the difference between BCP and DRP, how to calculate and apply recovery time objective and recovery point objective, backup strategies, and the business impact analysis. That's Gleim Study Unit 2.4, and there's actually a numeric calculation in that episode, so get ready for some math.

[HOST]: Looking forward to that. Homework for our listeners?

[EXPERT]: Work through the Gleim Study Unit 2.3 MCQs. Focus on three themes: identifying which service model a scenario describes, distinguishing the four deployment models — especially private versus community — and applying the shared responsibility model to determine whether a described control failure belongs to the provider or the customer.

[HOST]: Great advice. Listeners, check the show notes for links to NIST's cloud computing definitions and the AICPA's SOC resources, plus the full IaaS/PaaS/SaaS responsibility table in the cheat sheet. Until next time — remember, security OF the cloud is the provider's job, security IN the cloud is always yours. See you in Episode 8!

[EXPERT]: See you then! [laughs]
