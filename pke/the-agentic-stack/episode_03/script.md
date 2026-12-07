# Episode 3: Tool Use, Function Calling, and the Action Layer

[HOST]: Welcome back to The Agentic Stack! I'm your host, and we're building up our understanding of AI systems layer by layer. In our first two episodes, we covered the foundation - what LLMs actually are - and the reasoning layer with prompt engineering. Today we're adding what might be the most game-changing layer yet: the action layer. [pauses] And with me is our expert who's going to help us understand how LLMs go from just talking to actually doing things in the real world.

[EXPERT]: Thanks for having me back! [laughs] You know, this episode is where things get really exciting because we're moving from "text in, text out" to what I like to call "thought in, action out." 

[HOST]: Okay, that sounds powerful, but I have to admit I'm not entirely sure what that means. Can you show me what this looks like in practice?

[EXPERT]: Absolutely. Let me give you a concrete example. Imagine you ask an AI assistant: "Do I need an umbrella for my 3pm meeting?" Now, in episodes 1 and 2, we learned how an LLM could give you a generic response about checking the weather. But with tool use - what we're covering today - watch what happens. [pauses] The LLM actually calls your calendar API to find out where your 3pm meeting is, then calls a weather API to check conditions at that location, then synthesizes both pieces of information to give you actionable advice.

[HOST]: Wait, so the LLM is actually making API calls? Like, real HTTP requests to external services?

[EXPERT]: Exactly! This is the fundamental shift. Instead of just generating text tokens, the LLM generates structured JSON that tells our runtime environment: "Hey, I need to call this specific function with these specific parameters." The runtime executes that call, gets the result, and feeds it back to the LLM, which then generates the final response.

[HOST]: That's... that's huge. So we're basically giving LLMs the ability to interact with any software system?

[EXPERT]: [laughs] You're getting it! And this is why I call it the action layer in our stack. We built the foundation with LLMs, added reasoning with prompts, and now we're adding the ability to take actions in the real world. Let me walk you through what this tool-use loop actually looks like under the hood.

[HOST]: Please do, because I'm trying to picture how this JSON generation works.

[EXPERT]: So the flow goes like this: User asks "What's the weather in Seattle?" The LLM, instead of hallucinating a weather report, generates a structured tool call in JSON format. Something like: `{"name": "get_weather", "arguments": {"location": "Seattle"}}`. Our runtime sees this, executes the actual weather API call, gets back real data like `{"temp": 72, "condition": "sunny"}`, and feeds that back to the LLM. Then the LLM generates the final response: "It's 72 degrees and sunny in Seattle today."

[HOST]: Okay, but how does the LLM know what tools are available? And how does it know the right format for calling them?

[EXPERT]: Great question! This is where function calling schema comes in. We have to teach the LLM about our tools using JSON Schema definitions. Let me show you what a weather tool definition looks like. [pauses] We define the name, a clear description, and the parameters it accepts. The description is crucial - it's basically API documentation for the LLM.

[HOST]: So it's like... the tool descriptions are specialized prompts that tell the LLM when and how to use each tool?

[EXPERT]: [laughs] You just connected this back to episode 2 perfectly! Yes, tool descriptions are essentially prompts, and all our prompt engineering principles apply. Clarity, context, constraints - they all matter when writing tool descriptions. A vague description like "gets weather" versus a precise one like "gets current weather conditions for a specific city or address" can make the difference between the LLM using the tool correctly or not at all.

[HOST]: This is making sense now. But I'm curious about performance. If the LLM has to make these API calls one by one, wouldn't that be really slow for complex tasks?

[EXPERT]: You've hit on one of the most important optimizations in modern tool use: parallel tool calls. Instead of calling tools sequentially, advanced models can generate multiple tool calls simultaneously. So for your umbrella question, the LLM might generate both the calendar call and the weather call at the same time, execute them in parallel, then synthesize the results. This turns what could be a 3x latency penalty into just 1x.

[HOST]: That's clever! But I'm starting to think about error handling. What happens when one of these tool calls fails?

[EXPERT]: [sighs] This is where production systems get tricky. You need robust error handling patterns. Let's say your weather API is down. The LLM needs to get meaningful error information back, not just a generic failure. I usually implement retry patterns with exponential backoff, and for critical failures, graceful degradation. Maybe the LLM says "I can't check the current weather, but based on yesterday's forecast..."

[HOST]: Okay, this is all starting to sound pretty complex. Are there standards or frameworks that make this easier?

[EXPERT]: Yes! This is where the Model Context Protocol, or MCP, comes in. It's an emerging standard that's trying to solve exactly this problem. Instead of every developer building their own tool integration from scratch, MCP provides a standardized server-client architecture. Think of it like... [pauses] remember how HTTP standardized web communication? MCP is trying to do that for tool connectivity across different LLM providers.

[HOST]: So with MCP, I could write a tool once and use it with OpenAI, Anthropic, Google's models?

[EXPERT]: That's the vision, yes. Right now, each provider has their own implementation details. OpenAI calls it "function calling," Anthropic calls it "tool use," Google has "function calling" too but with different nuances. MCP aims to abstract away those differences.

[HOST]: Let me ask about the different providers - are there meaningful differences in how they handle tools?

[EXPERT]: Absolutely. Let me break down the key differences. OpenAI supports up to 128 tools per conversation and has excellent parallel calling. Anthropic's Claude is limited to 64 tools but has really sophisticated reasoning about when to use them. Google's Gemini is somewhere in between. The open source ecosystem varies widely depending on which framework you're using.

[HOST]: What about forcing the LLM to use specific tools? Sometimes I might want to ensure certain functions get called.

[EXPERT]: Great question! Most providers support what's called "forced tool use" through parameters like `tool_choice`. You can say "you must use the calculator tool for this math problem" instead of letting the LLM try to do arithmetic in its head. [laughs] Trust me, you want to force calculator usage for anything beyond basic math.

[HOST]: [laughs] Noted! Now, let me try to build something concrete. Walk me through creating a simple multi-tool agent step by step.

[EXPERT]: Perfect! Let's build that weather and calendar assistant. First, we define our tools using JSON Schema. For the weather tool, we specify the name "get_weather," a description that explains it gets current conditions, and parameters that require a location string. For the calendar tool, same pattern but with a timeframe parameter.

[HOST]: And then when someone asks "Do I need an umbrella for my 3pm meeting?" what's the JSON that gets generated?

[EXPERT]: The LLM would generate an array of parallel tool calls. Something like: first call to get_calendar with timeframe "today" to find the meeting location, second call to get_weather with whatever location it determines. The beauty is that these execute simultaneously, so we get both results quickly.

[HOST]: And then the LLM looks at both results and synthesizes them?

[EXPERT]: Exactly! It might see that your 3pm meeting is at the downtown office and the weather shows rain starting at 2pm, so it responds: "Yes, you'll need an umbrella. Your meeting is downtown and rain is expected to start at 2pm."

[HOST]: This is really cool, but I'm starting to worry about security. We're basically giving an LLM the ability to call any API we define. What if someone tricks it into doing something malicious?

[EXPERT]: [pauses] You've identified one of the biggest challenges in production agent systems: tool call injection. A malicious user might craft a prompt that tricks the LLM into calling dangerous tools or calling safe tools with dangerous parameters. This is why production systems need strict permission boundaries.

[HOST]: What does that look like in practice?

[EXPERT]: Think principle of least privilege. If your agent only needs to read calendar events, don't give it the ability to create or delete them. Use sandboxing to isolate tool execution from your core systems. Implement rate limiting so a compromised agent can't make thousands of expensive API calls. And always validate tool parameters before execution - don't just trust what the LLM generates.

[HOST]: So it's not just about getting the tools to work, it's about making sure they can't be abused.

[EXPERT]: Exactly. And this extends to monitoring and observability too. You need to track which tools are being called, how often, what the costs are. Tool usage can get expensive fast if you're not careful, especially with APIs that charge per request.

[HOST]: Speaking of production, what about versioning? If I update a tool, how do I make sure existing agents don't break?

[EXPERT]: Tool versioning is crucial. I usually recommend semantic versioning for your tool schemas and maintaining backward compatibility whenever possible. If you need to make breaking changes, you might run multiple versions of the same tool temporarily while you update all the agents that depend on it.

[HOST]: This is making me think about our stack metaphor. We've got the foundation layer with LLMs, the reasoning layer with prompts, and now this action layer with tools. How do they all work together?

[EXPERT]: [laughs] Perfect question to wrap up! The action layer sits on top of everything we've built. The LLM foundation gives us the ability to understand and generate language. The prompt reasoning layer helps the LLM decide when and how to use tools. And now the action layer lets those decisions turn into real-world actions. It's like... the LLM is the brain, prompts are the thought process, and tools are the hands and eyes.

[HOST]: I love that analogy. So what should our listeners do to practice this?

[EXPERT]: Three concrete action items. First, define JSON schemas for three tools you use regularly - maybe email, calendar, weather. Practice writing clear descriptions and parameter specifications. Second, try the OpenAI or Anthropic tool-use API with a simple calculator tool - just observe that request-response cycle. And third, read the MCP specification overview at modelcontextprotocol.io to see where the industry is heading.

[HOST]: Those sound very doable. Before we wrap up, what's coming next in our stack?

[EXPERT]: Next episode, we're tackling memory and state management - how agents remember what they've done and maintain context across conversations. Because right now, our agents are essentially stateless. Every interaction starts from scratch. We'll explore how to give them memory so they can learn and improve over time.

[HOST]: That sounds fascinating. I'm already wondering how you store and retrieve memories for an AI agent. [pauses] Thank you for walking us through the action layer - this really does feel like the moment everything changes for AI systems.

[EXPERT]: [laughs] It absolutely is! Once you add tool use, you're not building chatbots anymore. You're building digital assistants that can actually get things done in the real world. Thanks for having me!

[HOST]: And thank you all for listening to The Agentic Stack. We're building this understanding layer by layer, and next time we'll see how to give our agents memory. Until then, go build some tools and watch your LLMs come to life!