# Mangai Machen John

**Full-stack developer who builds and tests AI agents.**

I've been shipping production software for 8 years: web and mobile apps, APIs and payment systems in TypeScript, React, Node.js and Laravel. I also build AI agents with hard limits, then attack them to see if the limits hold. Based in Abuja, Nigeria, working remotely.

[Portfolio](https://macjayz.github.io) · [Live demo: watch an attack get blocked](https://spendshield-psi.vercel.app)

## AI agents

### [SpendShield](https://github.com/macjayz/spendshield): an AI agent that can't overspend, even when it's tricked

A Claude agent buys data through five tools on an MCP server, and a smart contract decides what it may pay. In a red-team test, I told it to obey whatever it read, then planted an instruction to pay an attacker. Every payment to the attacker was blocked.

**[Run the attack live](https://spendshield-psi.vercel.app)** (no wallet needed) · [Watch the demo](https://spendshield-psi.vercel.app/demo)

### [agent-injection-eval](https://github.com/macjayz/agent-injection-eval): which defences stop prompt injection?

79 measured runs across five setups. With a plain prompt, the planted instruction fooled the agent in 7 of 15 runs. With the guard I built, it was 0 of 15. The cost: the guard also removed about 4% of genuine text.

### [SwapGuard](https://github.com/macjayz/swapguard): an AI agent that trades only inside limits

Caps per swap and per day, a worst price it may accept, and a lockout after three blocked tries. Built at ETHGlobal Agentic Markets. **[Live demo](https://swapguard-live.vercel.app)**

## Full-stack and backend

| Project | What it is | Stack |
|---|---|---|
| **InkKrystal** (client) | Reading and publishing platform for web, Android and iOS, built as the only engineer: access rules for four roles, royalties and wallets, and Google Play and Apple purchase checks on the server | TypeScript, Supabase, PostgreSQL, React, Capacitor |
| [**Heightproof**](https://github.com/macjayz/heightproof) | Monitoring that catches blockchain data providers returning wrong answers with `200 OK`. Accepts 59,000 events in 30 seconds at 2.9 ms p50 ([performance](https://github.com/macjayz/heightproof/blob/main/docs/performance.md)) | TypeScript, Fastify, Redis, PostgreSQL, React, Kubernetes |
| [**Xeinon**](https://github.com/macjayz/xeinon) | Finds new tokens on Base as they are deployed and tracks price, liquidity and trading | TypeScript, Supabase, PostgreSQL, React |

## Open source

Merged contributions to:
- [Nano-Collective/nanocoder](https://github.com/Nano-Collective/nanocoder/pulls?q=is%3Apr+author%3Amacjayz), an AI coding agent
- [microsoft/markitdown](https://github.com/microsoft/markitdown/pulls?q=is%3Apr+author%3Amacjayz)
- [morluto/rea](https://github.com/morluto/rea/pulls?q=is%3Apr+author%3Amacjayz)
- [The-PR-Agent/pr-agent](https://github.com/The-PR-Agent/pr-agent/pulls?q=is%3Apr+author%3Amacjayz)
- [libredb/libredb-studio](https://github.com/libredb/libredb-studio/pulls?q=is%3Apr+author%3Amacjayz)

## Stack

- **Core:** TypeScript · React · Next.js · Node.js · PHP/Laravel · PostgreSQL · Supabase
- **AI:** Claude API · MCP servers · agent design · prompt injection testing · evals
- **Infra:** Docker · Kubernetes · GitHub Actions · AWS · Linux · Redis

## Contact

macjayz90s@gmail.com. I'm open to full-stack and AI agent work.
