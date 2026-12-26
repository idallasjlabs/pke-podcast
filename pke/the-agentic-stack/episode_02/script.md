# Episode 2 Script: "Prompt Engineering and In-Context Learning"

[HOST]: Welcome back to The Agentic Stack! I'm your host, and today we're diving into what might be the most practical episode of this entire series. Last week, we built our foundation understanding what LLMs really are—those token-predicting transformers with their spotlight attention mechanisms. Today, we're learning how to actually talk to them effectively.

[EXPERT]: And this is where the rubber meets the road, honestly. I've seen teams spend months building complex RAG systems or fine-tuning models when they could have solved their problem with better prompting in an afternoon. [laughs] It's like having a conversation with someone brilliant but... particular about how you ask questions.

[HOST]: That's such a good way to put it! Before we get into the techniques, I have to share this story you told me about the ten-thousand-dollar prompt. Can you walk us through that?

[EXPERT]: Oh, this was wild. So I was consulting with this fintech company, and they were using GPT-4 to analyze customer support tickets. Their monthly OpenAI bill was getting ridiculous—like fifteen thousand dollars—and they came to me thinking they needed to switch to a cheaper model.

[HOST]: [laughs] Classic "it's too expensive, let's make it worse" solution.

[EXPERT]: Exactly! But I looked at their prompts and immediately saw the problem. They were sending the entire conversation history with every request, plus they had this massive system prompt that was basically their entire customer service manual. We're talking two thousand tokens per request, minimum.

[HOST]: Ouch. And tokens are money, right?

[EXPERT]: Direct correlation. So I spent about three hours rewriting their prompts. Instead of dumping the whole manual, I gave the AI a clear role: "You are a customer service analyst." Instead of the full conversation history, I extracted just the key context. And instead of asking it to "help analyze this ticket," I gave it specific extraction tasks with exact output formats.

[HOST]: And the result?

[EXPERT]: Average tokens per request dropped from two thousand to about five hundred. Same quality output, but their bill went from fifteen thousand to about four thousand a month. [pauses] That's a hundred and thirty thousand dollars saved per year, just by learning how to ask better questions.

[HOST]: That's incredible! And I imagine the responses were actually better too, not just cheaper?

[EXPERT]: Way better. When you give an LLM clear, specific instructions, it performs like a different model entirely. Which brings us to the core principle of prompt engineering: LLMs are incredibly capable, but they need structure to show that capability.

[HOST]: Okay, so let's break that structure down. When I write a prompt, what are the essential components I need to think about?

[EXPERT]: I use a five-part framework: Role, Task, Context, Constraints, and Format. Let me give you an example. Instead of saying "summarize this meeting," which is what most people do, you'd structure it like this: [pauses] "You are a senior project manager. Extract the key decisions and action items from this sprint planning meeting. The meeting covered three main topics: backlog prioritization, resource allocation, and timeline adjustments. Return exactly three to five action items, each under twenty words. Format as a JSON array with 'task' and 'owner' fields."

[HOST]: Wow, that's so much more specific. But isn't that a lot more work to write?

[EXPERT]: It is upfront, but here's the thing—you write that prompt once, and then you get reliable, consistent output every time. Versus the vague prompt where you're constantly having to regenerate and hope for something useful.

[HOST]: That makes sense. Now, I've been hearing terms like "zero-shot" and "few-shot" prompting. Can you explain what those actually mean?

[EXPERT]: Sure! Zero-shot means you give the LLM a task without any examples. You just describe what you want and trust that it knows how to do it. Few-shot means you include examples in your prompt to show the pattern you want.

[HOST]: When would I use each one?

[EXPERT]: Zero-shot works great when the task is straightforward and the LLM has strong training on it. Like, "Translate this English text to Spanish" or "Extract the email addresses from this text." The model knows what those tasks look like.

[HOST]: And few-shot?

[EXPERT]: Few-shot is magic for anything pattern-based or when you have specific formatting requirements. Let me give you a concrete example. Say you want to classify customer emails as urgent, normal, or low priority. With zero-shot, you might get inconsistent results—sometimes "high" instead of "urgent," sometimes explanations instead of just the category.

[HOST]: Right, it's interpreting your request but maybe not in exactly the way you want.

[EXPERT]: Exactly. But with few-shot, you'd include three to five examples: [pauses] "Email: 'My payment failed and I can't access my account.' Classification: urgent. Email: 'Can you send me a copy of my invoice?' Classification: normal." And so on. Now the LLM sees the exact pattern and format you want.

[HOST]: Why three to five examples specifically? Is there research behind that number?

[EXPERT]: There is! It turns out that's the sweet spot for most tasks. One or two examples often aren't enough to establish a clear pattern. But more than five starts hitting diminishing returns, plus you're burning tokens which costs money. [laughs] Remember, every example in your prompt gets processed every single time you use it.

[HOST]: Ah, the token economics again. Speaking of patterns, I keep seeing this phrase "Let's think step by step" in prompts. What's that about?

[EXPERT]: That's chain-of-thought prompting, and it's probably the most important technique to understand. Remember from last episode how LLMs generate tokens sequentially? Well, chain-of-thought leverages that sequential processing to improve reasoning.

[HOST]: How does that work exactly?

[EXPERT]: When you ask an LLM to show its reasoning process, you're essentially giving it more tokens to "think" before arriving at the final answer. It's like the difference between asking someone to solve a complex math problem in their head versus letting them work it out on paper.

[HOST]: That's a great analogy. When would I want to use chain-of-thought versus just asking for the direct answer?

[EXPERT]: Chain-of-thought shines for multi-step reasoning tasks. Debugging code, analyzing complex problems, mathematical calculations, logical puzzles. But—and this is important—it's overkill for simple tasks. If you're just asking for a fact or doing basic classification, chain-of-thought just wastes tokens.

[HOST]: Can you give me an example where it would help versus hurt?

[EXPERT]: Sure! Let's say you're troubleshooting a failed deployment. Instead of asking "Why did this deployment fail?", you'd prompt: "Let's debug this deployment failure step by step. First, analyze the error logs. Then check the configuration. Finally, provide specific remediation steps." The LLM will work through each step systematically instead of jumping to conclusions.

[HOST]: That makes total sense. Now, I've been struggling with getting consistent output formats from LLMs. Sometimes I ask for JSON and get markdown, sometimes I get extra explanation text wrapped around my JSON. How do I fix that?

[EXPERT]: [laughs] Oh, you've hit one of the classic prompt engineering pain points! Structured output is an art form. The key is being extremely specific about the format and using few-shot examples that show exactly what you want.

[HOST]: Walk me through how you'd do that.

[EXPERT]: Let me give you a real example. Say you want to extract infrastructure issues from incident reports. A naive prompt might be: "Extract issues from this incident report." But that's going to give you unpredictable output.

[HOST]: Right, it might give me a paragraph, bullet points, who knows what.

[EXPERT]: Exactly. So instead, I'd structure it like this: "You are an SRE analyzing incident reports. Extract the root cause and action items. Format as valid JSON with 'root_cause' and 'action_items' fields. Each action item must include 'task', 'owner', and 'deadline' fields."

[HOST]: That's much more specific. But would you include examples too?

[EXPERT]: Absolutely! I'd include two or three examples showing exactly the input format and the expected JSON output. Something like: [pauses] "Input: 'Database connection timeout at 2 AM, affected user login service...' Output: {'root_cause': 'Database connection pool exhaustion', 'action_items': [{'task': 'Increase connection pool size', 'owner': 'DBA team', 'deadline': '2024-01-15'}]}"

[HOST]: I see how that would train the model to follow that exact pattern. Now, you mentioned system prompts earlier. How are those different from regular prompts?

[EXPERT]: Great question! Think of the system prompt as the constitution for your AI assistant. It sets the fundamental behavior and personality that persists across an entire conversation, while user prompts are the specific tasks within that conversation.

[HOST]: Can you give me an example of when I'd use a system prompt?

[EXPERT]: Sure! Let's say you're building a code review assistant. Your system prompt might be: "You are a senior software engineer conducting code reviews. Always focus on security, performance, and maintainability. Be constructive but direct in your feedback. Format responses as markdown with clear sections for Issues, Suggestions, and Praise."

[HOST]: And then each user prompt would be the actual code to review?

[EXPERT]: Exactly! The system prompt establishes the reviewer's personality and standards, while each user prompt is a specific piece of code. This gives you consistent behavior across all reviews instead of the AI randomly deciding to be chatty one time and terse the next.

[HOST]: This is all making so much sense. But I have to ask—how do I know when I've hit the limits of prompt engineering? Like, when do I need to move beyond prompting to fine-tuning or other techniques?

[EXPERT]: That's a fantastic question, and honestly, most people give up on prompting way too early. I'd say you've hit the limits when you've tried structured prompts, few-shot examples, chain-of-thought, and you're still not getting reliable results for your specific domain.

[HOST]: What would be a sign that I need something more than prompting?

[EXPERT]: If you need the model to learn completely new facts that weren't in its training data, or if you need it to adopt a very specific writing style or domain expertise that's hard to capture in examples. Like, if you're trying to get it to write in the style of your company's internal documentation, and that style is really unique and complex.

[HOST]: That makes sense. Or if I need it to know about proprietary information that obviously wasn't in the training data.

[EXPERT]: Exactly! But honestly, [pauses] I've seen teams spend six months fine-tuning models when they could have solved their problem with a really well-crafted system prompt and some good examples. Prompt engineering should always be your first stop.

[HOST]: Before we wrap up, I want to make sure I understand how this fits into our stack metaphor. We talked about LLM fundamentals as Layer 1 last episode. Where does prompt engineering fit?

[EXPERT]: Prompt engineering is Layer 2—it's your interface layer. Layer 1 is understanding how the machine works: tokens, attention, next-token prediction. Layer 2 is learning how to communicate with that machine effectively. And next episode, we'll cover Layer 3: how to give that machine tools so it can actually take actions in the real world.

[HOST]: I love that progression. So if Layer 1 is understanding the spotlight, Layer 2 is learning how to direct it exactly where you want it to shine.

[EXPERT]: Perfect analogy! And Layer 3 will be teaching the spotlight to flip switches and push buttons. [laughs]

[HOST]: [laughs] I can't wait for that episode! Before we go, what are the three things you want listeners to try this week?

[EXPERT]: First, take a prompt you use regularly and apply the progression we talked about: start with zero-shot, add few-shot examples, then try chain-of-thought if it's a reasoning task. Measure the quality improvement at each step.

[HOST]: That's a great way to see the techniques in action.

[EXPERT]: Second, build a system prompt for a task-specific assistant using the persona plus constraints plus examples pattern. Really spend time getting the role and behavior right.

[HOST]: And third?

[EXPERT]: Try the same prompt with temperature set to 0.0 versus 1.0 and compare the outputs side by side. You'll immediately see how that parameter affects consistency versus creativity.

[HOST]: Those are perfect action items. Any final thoughts on prompt engineering?

[EXPERT]: Just this: prompt engineering is the highest-leverage skill in the entire agentic stack because it determines the quality of every single interaction you have with an LLM. [pauses] Master this layer, and everything else becomes so much easier.

[HOST]: That's a perfect way to end. Thanks for another incredibly practical episode. Next time, we're moving up the stack to talk about tool calling and function integration—how to turn our well-prompted LLMs into agents that can actually take actions in the real world.

[EXPERT]: Can't wait to dive into that! It's where things get really exciting.

[HOST]: Thanks for listening to The Agentic Stack. If you found this helpful, please share it with a fellow engineer who's wrestling with LLM prompts. Until next time, keep building!