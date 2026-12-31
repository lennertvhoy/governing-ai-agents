# Governing AI Agents

I like being able to give an AI assistant a job and get on with something else. If I have to repeat every step myself, I haven’t gained much. If all I get back is “Done”, how do I know what I’m putting my name to?

An AI agent is a program that uses artificial intelligence to choose its next action. It can use tools to carry out a task for you. You decide what it may do on its own, when it needs your permission and how you’ll check the result.

I use the same approach when an agent fixes a bug. It can edit files and run tests in a copy of the program. I decide whether to release the fix. Before you release one, try the input that broke the original. Does the revised program now do what you expected?

This guide shows how to share project notes across tools, set permissions and check an agent’s work. Reading requires no account or installation. Some coding examples use Git for version control or run on Linux.

I supplied the logs, notes, quotes and rough order. AI agents assembled the text.

- [Read the guide](https://lennertvhoy.github.io/governing-ai-agents/) in Overview, [Practical](https://lennertvhoy.github.io/governing-ai-agents/?depth=practical) or [Deep Dive](https://lennertvhoy.github.io/governing-ai-agents/?depth=deep).
- [Why 36 of 138 cloud runs failed hidden checks](https://lennertvhoy.github.io/governing-ai-agents/#benchmark) and [what happened with shorter instructions](https://lennertvhoy.github.io/governing-ai-agents/#shorter-instructions). Both examples are in the written guide. The recording is optional. [Read the full benchmark](https://lennertvhoy.github.io/field-notes/harness-benchmark/).
- [Full Overview](https://lennertvhoy.github.io/governing-ai-agents/essay.html) · [Overview PDF](https://lennertvhoy.github.io/governing-ai-agents/essay.pdf) · [Short edition](https://lennertvhoy.github.io/governing-ai-agents/short.html) · [Short PDF](https://lennertvhoy.github.io/governing-ai-agents/short.pdf).
- **Printable PDF:** [governing-ai-agents-teaching-edition.pdf](https://lennertvhoy.github.io/governing-ai-agents/governing-ai-agents-teaching-edition.pdf) (3.3 MiB, includes full Practical guide + all 7 Under the Hood panels + all 11 diagrams)
- **Spoken audio guide:** [governing-ai-agents-audio-guide.mp3](https://lennertvhoy.github.io/governing-ai-agents/governing-ai-agents-audio-guide.mp3) (27:56, 19.2 MiB, 10 embedded chapters with a full transcript on the web page)
- **Prompt template index:** [38 curated copy-paste prompts](https://lennertvhoy.github.io/governing-ai-agents/#prompt-library) (grouped by chapter, plus [4 end-to-end chained prompt workflows](https://lennertvhoy.github.io/governing-ai-agents/#chained-workflows))

## Chapters

- [Who decides what the agent can do?](https://lennertvhoy.github.io/governing-ai-agents/#mental-model)
- [1. When a Green Dashboard Hides a Stuck Queue](https://lennertvhoy.github.io/governing-ai-agents/#ch1) (`0:00`)
- [2. Why Long Chats Forget, and How to Share Memory](https://lennertvhoy.github.io/governing-ai-agents/#ch2) (`2:17`)
- [3. Why Short Prompts Work Once Files Carry the Weight](https://lennertvhoy.github.io/governing-ai-agents/#ch3) (`5:32`)
- [4. Why Passing Tests Still Miss Bugs](https://lennertvhoy.github.io/governing-ai-agents/#ch4) (`8:02`)
- [5. How Helpful Agents Get in Your Way, and Six Real Limits](https://lennertvhoy.github.io/governing-ai-agents/#ch5) (`10:15`)
- [6. Managing Dozens of Projects Without Collisions](https://lennertvhoy.github.io/governing-ai-agents/#ch6) (`12:39`)
- [7. Keeping Work and Personal Data Apart, and Avoiding Duplicate Sends](https://lennertvhoy.github.io/governing-ai-agents/#ch7) (`15:15`)
- [8. Deciding What Runs Now, and Unfreezing the Queue](https://lennertvhoy.github.io/governing-ai-agents/#ch8) (`17:38`)
- [9. Less Scaffolding, Higher Abstraction: The Human Job at Layer 9](https://lennertvhoy.github.io/governing-ai-agents/#ch9) (`20:05`)
- [10. Your First AI-Assisted Project](https://lennertvhoy.github.io/governing-ai-agents/#ch10) (`25:27`)
- [Prompt Template Index (38 templates)](https://lennertvhoy.github.io/governing-ai-agents/#prompt-library)

## Self-contained build and licenses

The web page (`index.html`) is a single self-contained static HTML file with inline styles, scripts, diagrams, and embedded fonts. It uses no analytics, no cookies, and no third-party requests. Audio loads only when you click Play or select a chapter.

- **Guide text, diagrams, PDF, and audio:** Creative Commons Attribution-ShareAlike 4.0 International (see [`LICENSE`](LICENSE)).
- **Embedded typefaces:** SIL Open Font License 1.1 (texts in [`licenses/`](licenses/)): Source Serif 4 (The Source Serif 4 Project Authors) and "Notes Mono", a renamed subset of IBM Plex Mono (IBM Corp.).
