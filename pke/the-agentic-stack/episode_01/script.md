# Episode 1 Script: "What Is an LLM, Really?"

[HOST]: Welcome to The Agentic Stack, where we build your understanding of AI systems from the ground up. I'm your host, and today we're starting with what might be the most expensive autocomplete system ever built. I've got my laptop open here, and I'm about to show you something that cost over a hundred million dollars to create.

[EXPERT]: [laughs] I love that framing. Go ahead, show me what you've got.

[HOST]: Alright, I'm opening up the OpenAI playground, and I'm going to type the beginning of a Python function. Just this: "def calculate_compound_interest(principal, rate, time):" and then I'm going to hit submit. [pauses] And... wow. It just wrote the entire function, complete with documentation, error handling, and even example usage. This autocomplete just derived the compound interest formula from scratch.

[EXPERT]: That's exactly the paradox we need to unpack today. What you just witnessed looks like magic, but it's actually something much more fascinating and, honestly, more useful once you understand what's happening under the hood.

[HOST]: So what is happening? Because this doesn't feel like the autocomplete in my text editor.

[EXPERT]: The key insight is that modern language models like GPT-4 are fundamentally next-token predictors, but they're operating at a scale and sophistication that creates what we call emergent behaviors. Think of it this way - when you typed that function signature, the model wasn't retrieving the compound interest formula from some internal database. Instead, it was predicting, token by token, what text would most likely come next based on patterns it learned from analyzing billions of documents.

[HOST]: Wait, let me make sure I understand this. You're saying it's predicting each word individually?

[EXPERT]: Not quite words - tokens. And this is where we need to build our foundation layer. Everything in the LLM world revolves around tokens, which are the basic units these models work with. Let me give you a concrete example. [pauses] Take the phrase "Hello, world!" - to you and me, that's three words. But to an LLM, it might be tokenized as "Hello", ",", " world", "!" - so four tokens.

[HOST]: That's interesting. Is there a rule for how this tokenization works?

[EXPERT]: There's a rough rule of thumb that's incredibly useful for practitioners: one token is approximately four characters, or about three-quarters of a word. So if you want to estimate how many tokens are in a piece of text, just divide the character count by four. This becomes crucial when you're thinking about API costs or context limits.

[HOST]: API costs - right, because these services charge by the token?

[EXPERT]: Exactly. Let's say you're building an application that processes user documents. If someone uploads a 10,000 character document, that's roughly 2,500 tokens. With GPT-4 pricing at around 3 cents per thousand tokens for input, you're looking at about 7.5 cents to process that document. But here's where it gets interesting - the model's response also costs tokens, typically at a higher rate for output.

[HOST]: So understanding tokens isn't just academic - it directly impacts my application's economics.

[EXPERT]: Absolutely. And tokens are the foundation layer of our entire stack metaphor. Everything we'll discuss in future episodes - prompt engineering, retrieval systems, agent chains - all builds on this token-based foundation. [pauses] But let's go deeper into what makes these models actually work.

[HOST]: Please, because I'm still struggling with how predicting the next token leads to writing coherent code.

[EXPERT]: This is where the transformer architecture comes in, and I want to give you an intuitive way to think about it. Imagine you're in a dark room with a spotlight, but this spotlight can somehow illuminate multiple objects simultaneously. In traditional processing, you'd read text sequentially - word by word, left to right. But transformers use something called self-attention, which is like that magical spotlight that can focus on all parts of the input text at once.

[HOST]: So when the model saw my function signature, it wasn't just looking at the last word?

[EXPERT]: Exactly right. The self-attention mechanism allows each token to "attend to" or be influenced by every other token in the context. So when it's predicting what comes after "def calculate_compound_interest(principal, rate, time):", it's simultaneously considering the function name "calculate_compound_interest", the parameter names "principal", "rate", "time", and using all of that context to inform its predictions.

[HOST]: That's fascinating, but how does it know what compound interest actually is? Did someone teach it finance?

[EXPERT]: This gets to one of the most remarkable aspects of these systems. During training, the model processed vast amounts of text - textbooks, code repositories, documentation, forums. It learned statistical patterns about how concepts relate to each other. So it's not that someone explicitly taught it the compound interest formula, but rather it learned from seeing thousands of examples where those parameter names appeared together in financial contexts.

[HOST]: So it's making educated guesses based on patterns it's seen before?

[EXPERT]: That's a great way to put it. And this is where scale becomes absolutely crucial. The "70B" or "175B" numbers you see in model names? Those represent parameters - think of them as learned connections or associations. GPT-3 had 175 billion parameters. The latest models can have over a trillion. Each parameter represents a tiny piece of learned knowledge about how language and concepts relate.

[HOST]: [pauses] I have to ask - is bigger always better?

[EXPERT]: [laughs] That's the million-dollar question, literally. Here's where it gets really interesting: there's something called emergent capabilities. GPT-2, which had 1.5 billion parameters, was impressive but limited. When OpenAI scaled up to GPT-3 with 175 billion parameters, suddenly the model could do things that smaller models simply couldn't - like few-shot learning, where you give it just a couple examples and it generalizes to new cases.

[HOST]: So there are qualitative jumps, not just gradual improvements?

[EXPERT]: Exactly. It's like the difference between having enough neurons to recognize shapes versus having enough to understand abstract concepts. But here's the practical consideration for builders: bigger models are more expensive to run and slower to respond. Sometimes a smaller, specialized model will outperform a general-purpose giant on specific tasks.

[HOST]: This brings up something I've been wondering about - I keep hearing about different model families. GPT, Claude, Llama... how do I make sense of all these options?

[EXPERT]: Let's break this down using a build-versus-buy framework, which is how most practitioners should think about it. [pauses] On one side, you have closed models like GPT-4 from OpenAI, Claude from Anthropic, and Gemini from Google. These are state-of-the-art, you access them via API, but you pay per token and your data goes through their servers.

[HOST]: And the alternative?

[EXPERT]: Open weights models like Meta's Llama family or Mistral's models. "Open weights" means the actual model parameters are publicly available. You can download them and run them on your own infrastructure. No per-token costs once you're set up, complete data privacy, but you need to handle the infrastructure complexity.

[HOST]: That sounds like a classic build-versus-buy decision. When would I choose each approach?

[EXPERT]: Great question. If you're prototyping or have variable usage patterns, the API approach often makes sense - you get cutting-edge performance with zero infrastructure overhead. But if you're processing sensitive data, have predictable high volume, or need complete control over the model behavior, self-hosting open weights models becomes attractive. [pauses] There's another factor too: context windows.

[HOST]: Context windows - I've heard this term but I'm not sure what it means in practice.

[EXPERT]: Think of the context window as the LLM's working memory - it's the maximum amount of text the model can consider at once. Early models had 4,000 token windows. Modern models range from 32K to over a million tokens. To put that in perspective, 4K tokens is roughly a few pages of text, while 1 million tokens could be an entire novel or a substantial codebase.

[HOST]: So a larger context window means I can give it more information to work with?

[EXPERT]: Exactly, but there's a trade-off. Larger context windows are more expensive to process and slower to run. If you're building a chatbot that just needs to remember the last few exchanges, you don't need a million-token context. But if you're building a code review tool that needs to understand an entire repository, that large context becomes essential.

[HOST]: This is starting to make sense, but I want to clarify something. When I'm using ChatGPT or Claude, am I training the model?

[EXPERT]: No, and this is a crucial distinction that trips up a lot of people. What you're doing is called inference - you're running a pre-trained model to generate predictions. Training is the incredibly expensive process of teaching the model patterns from massive datasets. We're talking hundreds of millions of dollars and months of compute time for frontier models.

[HOST]: So the expensive part already happened, and I'm just using the result?

[EXPERT]: Exactly. When you send an API request, you're paying for the computational cost of running inference - having the model process your input and generate a response. This typically costs fractions of a cent per request, not millions of dollars. [pauses] Think of it like the difference between building a factory and buying products from that factory.

[HOST]: That makes the economics much clearer. But I have to ask - are these models actually understanding what they're processing, or are they just very sophisticated pattern matching?

[EXPERT]: [laughs] You've hit on one of the biggest debates in AI right now. From a practical standpoint, it doesn't matter whether they "understand" in the way humans do. What matters is that they can perform useful tasks by predicting statistically likely continuations of text. They're not databases retrieving stored facts - they're generating responses that are likely to be appropriate based on their training patterns.

[HOST]: So when the model completed my compound interest function, it wasn't looking up the formula somewhere?

[EXPERT]: Right. It generated text that follows the statistical patterns it learned about how compound interest functions are typically written. The remarkable thing is that this statistical approach can produce functionally correct code, coherent explanations, and creative solutions. [pauses] But here's what's really exciting for builders: understanding this token prediction model helps you work with LLMs more effectively.

[HOST]: How so?

[EXPERT]: Well, if you know the model is predicting the most likely next token, you can craft your prompts to guide it toward the kind of response you want. If you understand context windows, you can architect your applications to stay within limits or chunk information appropriately. If you understand the difference between model families, you can choose the right tool for your use case and budget.

[HOST]: It sounds like we've just laid the foundation for everything else in this series.

[EXPERT]: That's exactly right. Think of what we've covered today as the foundation layer of our stack. Tokens are the currency everything operates in. The transformer architecture with self-attention is the engine that processes those tokens. Parameters determine the model's capability. Context windows define the working memory. And the inference versus training distinction shapes how you'll actually use these systems.

[HOST]: So what's coming next? How do we build on this foundation?

[EXPERT]: In our next episode, we're going to explore prompt engineering - the art and science of communicating effectively with these token prediction systems. Now that you understand how LLMs work under the hood, we can dive into techniques that leverage that knowledge to get better, more consistent results. [pauses] We'll look at why certain prompting strategies work, how to debug when things go wrong, and how to design prompts that scale across different models and use cases.

[HOST]: Before we wrap up, what should listeners do right now to cement this understanding?

[EXPERT]: Three concrete action items. First, go to the OpenAI or Anthropic API playground and submit a few prompts. Pay attention to how changing the temperature setting affects the randomness of outputs - this directly relates to the token prediction process we discussed. Second, take a paragraph you've written and count the tokens using a tool like tiktoken or Anthropic's token counter. See how close the four-character rule gets you. And third, read just the abstract of the original "Attention Is All You Need" paper - it's one paragraph that introduces the transformer architecture we talked about today.

[HOST]: Those sound like great ways to get hands-on with these concepts. Any final thoughts on why understanding this foundation matters?

[EXPERT]: Here's the key insight: LLMs aren't magic, but they're not simple either. They're sophisticated statistical systems that exhibit emergent capabilities at scale. Understanding token prediction helps you prompt better, estimate costs accurately, choose the right models, and debug issues when they arise. [pauses] Most importantly, it gives you the foundation to understand everything we'll build on top in the coming episodes.

[HOST]: Perfect. That's a wrap on episode one of The Agentic Stack. We've explored what LLMs really are under the hood - sophisticated next-token predictors with emergent capabilities that scale. Next time, we'll dive into prompt engineering and how to communicate effectively with these systems. Thanks for joining us, and don't forget to try those action items. Until next time, keep building.

[EXPERT]: Thanks for having me. See you in the next layer of the stack.