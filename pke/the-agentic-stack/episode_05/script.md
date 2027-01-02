# Episode 5: Coding Agents — From Autocomplete to Autonomous

[HOST]: Welcome back to The Agentic Stack! I'm your host, and we're on episode five, where things get really interesting. We've built up our foundation with LLMs, prompting, tool use, and RAG. Now we're going to see how all those pieces come together in the wild. Today we're talking about coding agents — and I have to say, this is where AI went from "neat party trick" to "holy crap, this is actually changing how I work."

[EXPERT]: [laughs] Yeah, I love that reaction because it's so common. Coding agents are really the first place where most developers encounter truly autonomous AI. They're not just suggesting the next line of code anymore — they're reading your entire codebase, understanding your requirements, making complex changes across multiple files, and even running tests to make sure they didn't break anything.

[HOST]: Okay, so let me paint a picture here. Six months ago, I'm manually writing a sorting function, character by character. Then I get GitHub Copilot and suddenly I'm getting autocomplete on steroids. But last week, I literally told Claude to "refactor my entire user authentication module to use dependency injection" — and I went to grab coffee while it did the work. That's... that's not the same thing, is it?

[EXPERT]: Not even close! What you just described is the evolution from Stage 1 to Stage 4 coding agents. And it's happened incredibly fast. Let me break this down because understanding these stages is crucial for grasping where we're headed with all AI agents.

[HOST]: Alright, lay it on me. What are these stages?

[EXPERT]: So Stage 1 is **Autocomplete** — that's your GitHub Copilot experience. The AI predicts the next few lines based on what you've typed and the surrounding context. It's basically very sophisticated pattern matching from its training data.

[HOST]: Right, like really smart tab completion.

[EXPERT]: Exactly. Stage 2 is **Chat** — think ChatGPT or Claude where you ask coding questions and get back code snippets. You copy-paste the result into your editor. The AI isn't touching your actual files.

[HOST]: Got it, so that's still pretty manual on my end.

[EXPERT]: Right. Now Stage 3 is where it gets interesting — **Edit mode**. This is tools like Cursor or Claude Artifacts where the AI can make targeted changes to existing code. You point it at a file, describe what you want changed, and it modifies that specific file.

[HOST]: Okay, so now the AI is actually editing my code directly, but I'm still driving the process.

[EXPERT]: Exactly. And Stage 4 is **Autonomous** — tools like Aider, Devin, or Claude's new computer use capability. You give it a high-level task like "implement user authentication" and it figures out which files to read, what changes to make across multiple files, runs tests, handles errors, and commits the result to git.

[HOST]: [pauses] Wait, hold on. That last one sounds... kind of scary? Like, it's just running around my codebase doing whatever it wants?

[EXPERT]: [laughs] Yeah, that's everyone's first reaction! But here's the thing — the really good autonomous coding agents have sophisticated permission models and verification loops. They're not just running wild. Let me explain how they actually work under the hood.

[HOST]: Please do, because I'm simultaneously excited and terrified.

[EXPERT]: So the key insight is that all autonomous agents — not just coding agents — follow what we call the "agentic loop." For coding agents, it's: Explore, Plan, Edit, Verify, Iterate. Let me walk you through each step.

[HOST]: This sounds like it connects back to all the concepts we've covered in previous episodes.

[EXPERT]: Absolutely! The **Explore** step uses the RAG techniques from episode 4. The agent needs to understand your codebase before it can make changes. It'll use tools like file globbing, grep searches, and AST parsing to build a mental model of your code structure.

[HOST]: So it's doing the equivalent of a new developer getting familiar with the codebase?

[EXPERT]: Exactly, but much faster. It might read your README, look at your directory structure, examine key files to understand patterns and conventions. Some agents even build what's called a "repository map" — a high-level overview of what each file and module does.

[HOST]: Okay, that makes sense. What's the Plan step?

[EXPERT]: This is where the agent breaks down your high-level request into atomic changes. Instead of trying to do everything at once, it identifies which files need to be modified, in what order, and what the dependencies are between those changes.

[HOST]: So it's thinking through the problem before diving in.

[EXPERT]: Right, and this planning phase is crucial because it determines whether the agent will succeed or make a mess. Good agents will even explain their plan to you before executing it. Now, the **Edit** step is where the magic happens, and this is where we see a key architectural pattern.

[HOST]: What do you mean?

[EXPERT]: Instead of rewriting entire files, good coding agents use **diff-based editing**. They make surgical changes — find specific lines and replace them with new code. This is much more reliable than generating a whole new file and hoping it's correct.

[HOST]: Why is that more reliable?

[EXPERT]: Think about it — if I ask you to change one function in a 500-line file, would you rather I give you the exact lines to change, or would you rather I rewrite the entire file from scratch and hope I didn't introduce any typos or subtle bugs in the other 499 lines?

[HOST]: [laughs] Yeah, when you put it that way, the diff approach sounds way safer.

[EXPERT]: Exactly. And it makes rollback trivial — if something goes wrong, you can easily undo the specific changes. Now, the **Verify** step is what makes these agents actually reliable in practice.

[HOST]: This is where it runs tests?

[EXPERT]: Tests, linting, type checking — whatever verification tools you have set up. The agent doesn't just make changes and hope for the best. It actively checks whether its changes work. And here's the key part — if the verification fails, it reads the error messages and tries to fix the problems.

[HOST]: Wait, it can debug its own code?

[EXPERT]: Within limits, yes! If the tests fail or the linter complains, the agent can parse those error messages and attempt fixes. This is the **Iterate** part of the loop. It's not perfect, but it's surprisingly effective for common issues.

[HOST]: This is starting to sound like how I actually code — write something, run tests, fix errors, repeat.

[EXPERT]: [pauses] That's... actually a profound observation. These agents are essentially automating the inner loop of software development. The same cycle that human developers follow, just faster and more systematically.

[HOST]: Okay, I'm getting excited about this, but let's get practical. How do I actually use one of these autonomous coding agents? What does it look like in practice?

[EXPERT]: Great question! Let's do a quick walkthrough with Aider, which is probably the most mature open-source autonomous coding agent. You install it with pip, set your API key, and then you add files to the context.

[HOST]: So I'm telling it which files it's allowed to work with?

[EXPERT]: Right. You might run `aider src/main.py tests/test_main.py` to give it access to your main code and your tests. Then you just describe what you want: "Refactor the User class to use dataclasses and add type hints."

[HOST]: And then what happens?

[EXPERT]: Aider will first read both files to understand the current structure. Then it shows you its plan — "I'm going to convert the User class constructor to use the dataclass decorator, add type annotations for all fields, and update the tests accordingly." If you approve, it makes the changes and automatically runs your tests.

[HOST]: What if the tests fail?

[EXPERT]: This is where it gets really cool. Aider reads the test output, identifies what went wrong, and attempts to fix it. Maybe it forgot to import the `dataclass` decorator, or there's a type annotation error. It'll make another round of changes and run the tests again.

[HOST]: [pauses] Okay, that's genuinely impressive. But I have to ask — what about trust? How do I know it's not going to mess up my code?

[EXPERT]: This is where permission models come in, and different tools handle this differently. Aider has what I call a "manual approval" model — it shows you the exact changes it wants to make, and you approve or reject each one.

[HOST]: So I'm still in control.

[EXPERT]: Exactly. Other tools like some of the newer Claude integrations use a "tiered trust" model — they'll automatically apply simple changes like fixing typos or adding imports, but ask for approval on complex refactoring.

[HOST]: What about the "just do it" approach? Does that exist?

[EXPERT]: [laughs] Oh yes, and it's terrifying and amazing in equal measure. Some teams do run agents with full autonomy, especially in development environments with good CI/CD pipelines. The idea is that if the agent breaks something, the automated tests will catch it, and you can always roll back.

[HOST]: I feel like that requires a lot of confidence in your test suite.

[EXPERT]: Absolutely! And that's actually one of the hidden benefits of coding agents — they force you to have good tests and verification processes. If you're going to let an AI modify your code, you better have reliable ways to check that it didn't break anything.

[HOST]: That's a really interesting side effect. So these agents are actually pushing teams toward better development practices?

[EXPERT]: Exactly. Teams that adopt autonomous coding agents often end up with better test coverage, more consistent code style, and more robust CI/CD pipelines. The agents become a forcing function for good engineering practices.

[HOST]: Now I'm curious about the technical details. How do these agents manage to work with large codebases? Like, my current project has hundreds of files. How does the agent keep track of everything?

[EXPERT]: This is a huge challenge, and it comes down to context management. Remember, even the largest LLMs have limited context windows — maybe 128K tokens for GPT-4, which sounds like a lot but fills up quickly with code.

[HOST]: Right, so the agent can't just load my entire codebase into memory.

[EXPERT]: Exactly. Good agents use several strategies. First, they build that repository map I mentioned — a high-level overview of what each file does. Then they use relevance filtering to identify which files are actually relevant to the current task.

[HOST]: How do they figure out relevance?

[EXPERT]: It's often a combination of techniques. They might use embedding similarity to find files that are semantically related to your request. They'll look at import statements and dependency graphs to understand which files are connected. Some even use simple heuristics like "if we're modifying the User class, probably look at user-related test files."

[HOST]: That makes sense. So they're being strategic about what to pay attention to.

[EXPERT]: Right, and this is actually a preview of challenges we'll see with all autonomous agents. How do you manage context and attention when dealing with complex, multi-faceted environments? Coding agents have solved this problem better than most.

[HOST]: Speaking of comparing different approaches, I've heard of Copilot, Cursor, Aider, and now Claude can control computers directly. How do I choose between all these options?

[EXPERT]: Great question! It really depends on your workflow and trust preferences. Copilot is great for the autocomplete experience — it's seamlessly integrated into your editor and helps with the flow of writing code. Cursor gives you that plus the ability to chat about your code and make targeted edits.

[HOST]: And the autonomous ones?

[EXPERT]: Aider and similar CLI tools are perfect for larger refactoring tasks where you want to step back and let the agent work. They're also great for teams because they integrate naturally with Git workflows. The new Claude computer use capability is interesting because it can actually interact with any development environment, not just specific editors.

[HOST]: Wait, you mean it can literally click buttons and type in my IDE?

[EXPERT]: [laughs] Yeah, it's wild! It can take screenshots, see what's on your screen, click buttons, and type text. So it can work with any development environment, even ones that don't have specific AI integrations.

[HOST]: That sounds both incredibly powerful and slightly dystopian.

[EXPERT]: [laughs] I mean, fair! But the practical implications are huge. Instead of needing special integrations for every tool, you can just show the agent your development environment and it can figure out how to use it.

[HOST]: Alright, let me step back and ask about the bigger picture. We've talked about how coding agents work, but how reliable are they really? Should I trust them with important code changes?

[EXPERT]: The honest answer is that it depends on the task and your verification setup. For well-defined, pattern-based tasks — like "add logging to all API endpoints" or "convert this class to use type hints" — they're remarkably reliable, especially with good test coverage.

[HOST]: And for more complex tasks?

[EXPERT]: For complex architectural changes or tasks that require deep domain knowledge, they're more like very smart junior developers. They can do a lot of the mechanical work, but you need to review their approach and catch subtle issues they might miss.

[HOST]: So it's not about replacing developers, it's about augmenting them?

[EXPERT]: Exactly! The best teams I've seen use coding agents to handle the repetitive, mechanical aspects of development — refactoring, adding boilerplate, fixing style issues — while developers focus on architecture, business logic, and complex problem-solving.

[HOST]: That actually sounds like a pretty good division of labor. Before we wrap up, I want to make sure I understand how this connects to the bigger picture of the series. How do coding agents relate to the other types of agents we'll be covering?

[EXPERT]: This is the key insight — the patterns we've discussed today are universal. The explore-plan-edit-verify loop? That's the same pattern you'll see in infrastructure agents that manage cloud resources, workflow agents that coordinate business processes, and even multi-agent systems.

[HOST]: So coding agents are like the training wheels for understanding autonomous agents in general?

[EXPERT]: [pauses] That's a great way to put it! Coding agents are the most mature autonomous agents in production today. They've solved problems around context management, verification loops, and permission models that every other type of agent needs to solve.

[HOST]: And the diff-based editing approach — does that generalize to other domains?

[EXPERT]: Absolutely! The principle of making minimal, targeted changes rather than wholesale rewrites applies everywhere. Infrastructure agents use similar approaches when modifying configuration files. Business process agents make incremental changes to workflows rather than rebuilding them from scratch.

[HOST]: This is really clicking for me. So understanding coding agents gives us a template for understanding all autonomous agents.

[EXPERT]: Exactly! And that's why this episode is so crucial in our series. We're moving from tools that humans control to agents that can act autonomously. The patterns we've learned here — the agentic loop, context management, verification strategies, permission models — these are the building blocks for everything that comes next.

[HOST]: Alright, let's wrap up with some concrete next steps for our listeners. What should people actually do with this information?

[EXPERT]: First, try a coding agent on a real task in your codebase. I'd recommend starting with Aider or Claude's coding features. Pay attention to the tool calls it makes and observe the verification loop in action. Second, compare the same task across two different coding agents — you'll start to see the differences in their approaches and quality.

[HOST]: And third?

[EXPERT]: Review your team's code review process and identify which checks could be automated by a coding agent's verification loop. This will help you understand where agents can fit into your existing workflow and what guardrails you need.

[HOST]: Perfect. So next episode, we're moving from code to infrastructure. We'll see how these same patterns apply to agents that manage cloud resources, deploy applications, and handle DevOps workflows. The agentic loop continues, but now it's operating on servers instead of source code.

[EXPERT]: [laughs] And the stakes get higher! When a coding agent makes a mistake, you might break a test. When an infrastructure agent makes a mistake, you might take down production.

[HOST]: [laughs] Great, no pressure there! Thanks for walking us through the evolution of coding agents and showing us the patterns that will guide the rest of our journey into autonomous systems.

[EXPERT]: Thanks for having me! See you next time when we explore infrastructure agents and the brave new world of autonomous DevOps.

[HOST]: That's a wrap on episode 5 of The Agentic Stack. Remember, we're building our understanding layer by layer — from LLMs to prompts to tools to knowledge retrieval, and now to autonomous agents. Next time, we'll see how these agents manage the infrastructure that powers our applications. Until then, go try a coding agent and see the future of development in action!