Hey, I'm Anderson — a Software Engineer from Brazil, working across the stack with a focus on system architecture and AI tooling.

My day-to-day is TypeScript: NestJS and Node on the backend, Next.js and React on the front, AWS for infrastructure. Most of what I build lately sits around AI agents — not the demos, but the parts that decide whether an agent is actually usable in production: shared tool definitions, guardrails, deterministic tests, and the unglamorous plumbing around LLM calls.

That interest turned into a few open-source projects. [agentbridge](https://github.com/Andsu-dev/agentbridge) lets you define an agent tool once and either call it in-process or serve it over MCP, so the same definition works in both worlds. [llmtape](https://github.com/Andsu-dev/llmtape) records real LLM API calls once and replays them deterministically in tests, which makes it possible to assert exactly which tools an agent called instead of hoping the model behaves. [portfolio-base](https://github.com/Andsu-dev/portfolio-base) is a minimalist portfolio template for developers — clone it, customize it, publish in minutes.

More recently I've been writing native Swift. [speech.md](https://github.com/Andsu-dev/speech.md) is a macOS app for voice transcription that runs entirely on-device: dictate into any app with a global hotkey, record meetings with your microphone and the system audio on separate channels, and transcribe audio files. No server, no account, nothing leaving your Mac.

I care about software that holds up outside the happy path — clear architecture, honest error handling, and interfaces that don't make people guess. Whether that means designing an API, cutting a dependency, or rewriting something simpler, I'd rather ship the version that still makes sense six months later.

You can find more of my work on my [portfolio](https://www.andersonbrdev.com/), [LinkedIn](https://linkedin.com/in/anderson-medeiros-dev), [X](https://x.com/andersonbrdev), and [GitHub](https://github.com/Andsu-dev?tab=repositories).
