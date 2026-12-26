# Episode 4: Retrieval-Augmented Generation (RAG)
*The Knowledge Layer*

[HOST]: Welcome back to The Agentic Stack! I'm your host, and we're building our understanding of AI systems layer by layer. In our first three episodes, we covered LLM fundamentals, prompt engineering, and function calling. Today we're adding what might be the most practical layer yet — the knowledge layer through Retrieval-Augmented Generation, or RAG.

[EXPERT]: That's right. And RAG solves a problem that every developer hits when they start working with LLMs seriously. You're building something cool, everything's working great, and then someone asks your AI assistant about your company's vacation policy or the latest product specs, and it just... [pauses] makes something up.

[HOST]: [laughs] Right, because the LLM was trained on data from 2021 and has no idea what happened at your company last Tuesday.

[EXPERT]: Exactly! RAG is how we bridge that gap. Think of it as giving your LLM a research assistant that can pull up relevant documents before answering any question. The LLM still does the reasoning and language generation, but now it's working with actual facts instead of hallucinated ones.

[HOST]: So where does RAG fit in our stack we've been building?

[EXPERT]: RAG sits right on top of the function calling layer we covered in episode three. Remember how we talked about tools extending LLMs beyond just text generation? Well, retrieval is essentially a specialized tool — but it's such a fundamental one that it deserves its own layer. When your LLM needs to answer a question, it can "call" the retrieval system to get relevant context, then use that context to generate a grounded response.

[HOST]: That makes sense. So walk me through what actually happens when I ask a RAG system a question.

[EXPERT]: Sure! Let's use a concrete example. Say you're building a customer support bot for a SaaS company, and someone asks "What's your refund policy for annual subscriptions?" Here's what happens behind the scenes:

The system takes that question and searches through your indexed company documents — support docs, legal policies, FAQ pages. It finds the most relevant chunks of text, then feeds those chunks to the LLM along with the original question. The LLM can now answer based on actual policy documents rather than guessing.

[HOST]: Okay, but how does it actually "search" through documents? I'm guessing it's not just doing a Control-F for keywords.

[EXPERT]: Great question! This is where the magic happens. RAG systems use something called semantic search, which understands meaning, not just keywords. It converts both your documents and the user's question into numerical vectors — embeddings — that capture semantic meaning. Then it finds documents whose vectors are closest to the question's vector in this high-dimensional space.

[HOST]: Wait, hold on. [pauses] Vectors? Are we doing linear algebra here?

[EXPERT]: [laughs] I know it sounds scary, but you don't need to understand the math! Think of embeddings like GPS coordinates for meaning. The sentence "What's your refund policy?" and "How do I get my money back?" would have very similar coordinates because they mean similar things, even though they share no keywords.

[HOST]: Ah, okay. So it's like having a really smart search that understands context and meaning, not just exact word matches.

[EXPERT]: Exactly. And the beautiful thing is, you don't build these embedding models yourself. OpenAI has text-embedding-ada-002, there are open source alternatives like sentence-transformers, and they just work. You send them text, you get back a vector of numbers that represents the meaning.

[HOST]: Alright, so I've got my documents turned into vectors. Where do I store all this stuff? My regular database doesn't seem like the right tool.

[EXPERT]: You're absolutely right. This is where vector databases come in. Traditional databases are great at exact matches — find all users where email equals "john@example.com" — but terrible at finding "similar" vectors. Vector databases like Pinecone, Weaviate, or even Chroma for local development are optimized for this kind of similarity search.

[HOST]: Is this where we hit the classic build-vs-buy decision you keep talking about?

[EXPERT]: Absolutely! For prototyping, I always recommend starting with Chroma — it's open source, runs locally, and you can have a RAG system running in about 20 lines of Python. But if you're going to production with millions of documents and thousands of users, you might want a managed service like Pinecone that handles scaling, backups, and availability.

[HOST]: Okay, so I've got my documents embedded and stored. But before we get to the retrieval part, I'm curious about something. How do you actually break up documents for this? Like, do you just split them into random chunks?

[EXPERT]: Oh, this is where RAG gets really interesting! Chunking strategy can make or break your system. The naive approach is fixed-size chunking — just split every 512 tokens with maybe 50 tokens of overlap. It's simple, but you'll cut sentences in half, split tables, break code blocks.

[HOST]: That sounds like it would mess up the meaning pretty badly.

[EXPERT]: Exactly. So you've got smarter strategies. Semantic chunking tries to keep related ideas together. Document-structure-aware chunking respects headers, paragraphs, code blocks. For technical docs, I often recommend splitting on headers first, then subdividing if sections are too long.

[HOST]: Give me a concrete example of where chunking strategy really matters.

[EXPERT]: Sure! Let's say you're building RAG for a legal firm. You've got a contract that says "Payment terms: Net 30 days. Late fees: 2% per month after grace period." If your chunking cuts that in half, you might retrieve just "Late fees: 2% per month" without the crucial context about the grace period. Your LLM might tell someone they'll be charged immediately, which is wrong and potentially costly.

[HOST]: [sighs] Okay, so chunking is more art than science. What about the actual retrieval part? How many chunks do you typically pull back?

[EXPERT]: Great question! This is all about balancing precision and recall. Retrieve too few chunks and you might miss important context. Retrieve too many and you'll hit the LLM's context window limits, plus add noise that confuses the generation.

I typically start with 3-5 chunks for simple questions, maybe 10-15 for complex ones. But here's a pro tip — you don't have to stick with pure vector search. Hybrid search combines semantic similarity with good old keyword matching. Sometimes the user literally mentions a specific product name or policy number, and you want exact matches for those.

[HOST]: So you're doing both fuzzy semantic search and exact keyword search at the same time?

[EXPERT]: Exactly! And then you can re-rank the results. Maybe you get 20 chunks from hybrid search, then use a separate model to score how relevant each one actually is to the question, and keep only the top 5. This is getting pretty sophisticated, but the tooling exists to make it manageable.

[HOST]: This is starting to sound like a lot of moving parts. Is RAG always the right choice, or are there times when you should just fine-tune a model instead?

[EXPERT]: Fantastic question! This is probably the most important decision point for practitioners. Here's my decision framework: if you need the model to learn new facts that change frequently, use RAG. If you need the model to change its behavior or writing style, fine-tune.

[HOST]: Can you give me some concrete examples of each?

[EXPERT]: Absolutely. Customer support bot that needs to know current product features and pricing? RAG — because that information changes monthly. Code assistant that needs to follow your company's specific coding style and patterns? Fine-tuning — because that's about behavior, not facts.

[HOST]: What about cost? I imagine these approaches have very different cost profiles.

[EXPERT]: They do! RAG has higher inference costs because you're doing retrieval on every query, but zero training costs. Fine-tuning has high upfront training costs but lower inference costs since the knowledge is baked into the model weights. Plus, with RAG, you can update your knowledge base instantly. With fine-tuning, you need to retrain the entire model.

[HOST]: [pauses] Wait, I think I might be misunderstanding something. With RAG, doesn't the LLM still need to fit all those retrieved chunks into its context window? What if I retrieve too much information?

[EXPERT]: You're absolutely right to worry about that! This is one of the biggest practical challenges with RAG. GPT-4 has a 128k context window, which sounds like a lot until you're trying to stuff in 15 chunks of technical documentation plus your conversation history.

[HOST]: So what do you do when you hit that limit?

[EXPERT]: A few strategies. First, better chunking and retrieval — if your chunks are more relevant, you need fewer of them. Second, hierarchical retrieval — maybe first retrieve document titles or summaries, then drill down into the most promising ones. Third, and this is where we're heading in future episodes, you can have agents that do multiple RAG queries and synthesize the results.

[HOST]: Ah, so instead of trying to stuff everything into one context window, you have the agent do multiple focused lookups?

[EXPERT]: Exactly! But that's getting into multi-step reasoning, which we'll cover when we talk about full agent orchestration. For now, let's focus on getting a single RAG query working well.

[HOST]: Fair enough. So let's say I've built my RAG system — how do I know if it's actually working? How do I measure success?

[EXPERT]: This is where RAG gets really practical. You've got retrieval metrics and generation metrics. For retrieval, you care about precision — what percentage of retrieved chunks are actually relevant — and recall — what percentage of relevant chunks did you retrieve.

[HOST]: And for generation?

[EXPERT]: The big one is faithfulness — does the generated answer actually use the retrieved context, or is it still hallucinating? There's also answer relevancy — does it actually address the user's question? Tools like RAGAS can help you measure these automatically.

[HOST]: RAGAS?

[EXPERT]: R-A-G-A-S, it's an open-source evaluation framework specifically for RAG systems. You can set up automated testing where it checks whether your answers are grounded in the retrieved context and whether they actually answer the question asked.

[HOST]: That sounds incredibly useful for catching regressions. What are some common ways RAG systems fail in production?

[EXPERT]: [laughs] Oh, where do I start? Poor chunking that breaks context. Retrieval that pulls irrelevant documents because the embeddings don't capture domain-specific meaning. Context overflow where you retrieve too much. And my personal favorite — retrieval that works great on your test data but fails completely when users ask questions in ways you didn't anticipate.

[HOST]: That last one sounds painful. How do you defend against that?

[EXPERT]: Good evaluation data that includes real user queries, not just what you think they'll ask. And monitoring in production — track when users give thumbs down to answers, when they rephrase questions, when they abandon conversations. Those are all signals that your retrieval might be missing the mark.

[HOST]: This has been really helpful. Before we wrap up, can you give our listeners a concrete starting point? What should they actually go build this week?

[EXPERT]: Absolutely. Here's your homework: First, take 10 documents from your work — could be internal wikis, product docs, whatever — and embed them using either OpenAI's embedding API or a local sentence-transformers model. Experiment with chunk sizes of 256 versus 1024 tokens and see how it affects retrieval quality.

Second, set up a local vector store with Chroma or pgvector and run some similarity queries. Ask questions and see what chunks come back. You'll quickly get intuition for how semantic search works and where it breaks down.

Third, identify one use case at work where RAG could replace a manual lookup process. Maybe it's finding the right Slack thread, or looking up API documentation, or finding relevant code examples. Start simple, but start with a real problem.

[HOST]: Perfect. And I'm guessing this connects to what we'll cover in our next episode?

[EXPERT]: Exactly. Today we talked about RAG as a single retrieval step. But real agents often need to do multiple lookups, synthesize information from different sources, and reason about what they've found. Next episode, we'll talk about how agents orchestrate multiple tools and RAG queries to handle complex, multi-step tasks.

[HOST]: Excellent. So we're building from individual tools to full agent orchestration.

[EXPERT]: That's the stack! Each layer builds on the previous ones. RAG gives your LLMs access to knowledge, but agents give them the ability to reason about when and how to use that knowledge strategically.

[HOST]: Perfect. Thanks for walking us through the knowledge layer. For our listeners, all the resources we mentioned — Chroma, sentence-transformers, RAGAS, and example code — are linked in the show notes. 

[EXPERT]: And remember, RAG is one of those technologies that seems complex but becomes intuitive once you build it. Don't get paralyzed by all the options we discussed. Start with the simplest possible implementation and iterate from there.

[HOST]: Great advice. Next time on The Agentic Stack, we're diving into agent orchestration and multi-step reasoning. Until then, go embed some documents and see how semantic search feels in practice. Thanks for listening!