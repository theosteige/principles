# Lauren Tan (`@poteto`) — Modern Software Engineering Principles & Source Catalog

> **Scope & Recency:** Exhaustive, verified, reverse-chronological catalog of primary and high-signal secondary sources documenting how **Lauren Tan** ([`@poteto`](https://x.com/poteto) · [GitHub](https://github.com/poteto) · [`no.lol`](https://www.no.lol/)) builds software in the AI-agent era — spanning her work on the **React Compiler** core team (Meta), **Cursor** (`pstack`), and **Grok Bot** (SpaceXSI / xAI).
>
> **Last Updated:** `2026-12-20` · **Total Cataloged Sources:** 83 verified entries (talks, podcasts, X Articles, GitHub repos, X threads, official blog posts, and deep-dive third-party notes).

---

## Executive Overview

### Core Modern Engineering Principles

Lauren Tan's philosophy of AI-assisted software engineering is rooted in compiler engineering, systems thinking, and Andy Grove's *High Output Management*. Rather than treating coding agents as magic autocomplete or chasing raw lines-of-code throughput, she focuses on **engineering the environment so agents cannot easily produce slop**:

1. **Verification Is the Limiting Step (The "3-Minute Egg"):** Code generation is now cheap; the real bottleneck is proving that code works. Following Grove's breakfast-factory principle, you must build a closed-loop verification harness for *one* agent first (reproduce → fix → prove empirically with runtime evidence) before scaling to parallel or cloud agents.
2. **The Inverse Pyramid of Trusting Agents ("Poteto Pyramid"):** Spend the vast majority of your engineering effort at the widest, highest-leverage top layer and push recurring failures *upward*:
   - **Codebase & Architecture (Highest Leverage):** Strict module boundaries (e.g., Dune-style enforceable layouts), strong types that make illegal states unrepresentable, custom lint rules, and clear naming/directory structure.
   - **Deterministic Tooling & Runtime Verification:** Project-local verification skills, composable agent-friendly CLIs (`--dry-run`, actionable errors, `--help` with examples), and behavior-level feature maps so agents drive the running app like a real user.
   - **Layered Formal & Property-Based Verification:** TLA+ model checking, Lean 4 proofs, statecharts, fuzzing, and property-based UI tests for tricky concurrency/state-machine subsystems—while acknowledging formal methods only prove code matches a spec, never replacing empirical runtime checks.
   - **Skills, Prompts & Human Review (Narrowest Layer):** Concise, principle-driven skills and evidence-based reviews (reviewing artifacts, recordings, and traces rather than reading thousands of lines of raw diffs).
3. **Your Codebase Is Memory — Unstructured Text Is a Liability:** Markdown docs (`AGENTS.md`, sprawling rule files, specs) and inline code comments rot quickly and get blindly copied by agents like a virus. She advocates banning ~99% of comments (`/no-comments`), auditing and shrinking agent-facing prose (`/no-prose`), and encoding conventions into file paths, types, lints, and CI checks instead.
4. **Fix the Environment, Never Micromanage Chat:** If you correct an agent for the same mistake twice, stop nagging it in chat and encode the fix structurally (`/correct`, lint rules, tests, or a Git-versioned skill). Pair throughput metrics (e.g., 3,000–11,000 PRs/month) with quality counter-metrics (~0.5% revert rate) and dedicate "gardener" roles/bots (`samwise`) to prune entropy.
5. **Depth Before Parallelism & Fearless Parallelism:** Start with nothing—no pre-baked plugins or bloated markdown—and let rules emerge from real failure modes. Climb the **trust ladder** deliberately (single interactive agent → verification loop → skills & evals → cloud agents with their own computers → autonomous team bots).
6. **Intent, Taste & Vocabulary Are the Real Bottlenecks:** As models absorb coding mechanics (even rendering much of `pstack` temporary), leverage shifts to problem framing, taste, and precise domain vocabulary (*coyote time*, *hitstop*, *linearizability*, *information scent*, *progressive disclosure*). Never outsource writing or thinking to agents: **writing is thinking**.
7. **Individual Excellence Over "Software Factories":** She rejects centralized "software factories" as marketing buzzwords and planned economies—arguing instead for solid software engineering foundations that empower high-ownership, high-taste individuals and small specialist bot teams.

---

### Evolution of Her Thinking & Tooling (2024 → 2026)

| Era | Role / Context | Core Mental Model | Flagship Tooling & Artifacts | Key Shift |
| :--- | :--- | :--- | :--- | :--- |
| **2015–2020** | Ember / Netflix / Meta (`no.lol`) | Experience-first UI, pragmatic engineering over dogma, strong TypeScript type narrowing | [`no.lol`](https://www.no.lol/), [`hiring-without-whiteboards`](https://github.com/poteto/hiring-without-whiteboards) | Established emphasis on clear communication, UX craft, and type-level guarantees. |
| **2024–2025** | Meta — React Compiler Core Team | Encode invariants in compilers and static-analysis lints rather than human discipline | [React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1), *"Forget About Memo"* | Direct blueprint for her later agent ethos: enforce correctness mechanically at compile/lint time. |
| **Early 2026 (Jan–May)** | Post-Meta sabbatical → Cursor | **Deepcoding** over vibecoding; front-load high-signal context; persistent memory & local skill orchestration | [`poteto/noodle`](https://github.com/poteto/noodle), [`poteto/brainmaxxing`](https://github.com/poteto/brainmaxxing), [`poteto/how`](https://github.com/poteto/how), *How I Use Cursor* | Moved from single-chat prompting to structured memory vaults, worktree orchestration, and onboarding agents like new hires. |
| **Mid 2026 (Jun–Sep)** | Cursor → SpaceXSI / Grok Bot | **Loops You Can Trust**; verification as critical infrastructure; "worktrees are dead, cloud agents are the future" | [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack), [`verification-skill-example`](https://github.com/poteto/verification-skill-example), *"2,500 PRs"* talk | Shifted from local worktrees to cloud agents + verification swarms + behavior-level feature maps; scaled to 2,500+ personal PRs/month. |
| **Late 2026 (Oct–Dec)** | SpaceXSI / Grok Bot 1.0 | **Codebase as Memory**; Inverse Trust Pyramid; TLA+/Lean formal verification; anti-prose; specialist bot teams | `pstack` v0.15.51 (`/statechart`, `/no-comments`, `/no-prose`, `/reframe`), Grok Bot 1.0, *"All Code Is Slop (Except Mine)"* | Deleted markdown bloat & comments; spent ~70% of tokens on verification (11k team PRs/mo, ~0.5% revert); pivoted focus from code mechanics to intent, vocabulary, and AI-first languages. |

---

### Quick Reference: Primary Hubs & Evergreen Repositories

| Resource | Type | Active Dates | URL | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`cursor/plugins/pstack`** | GitHub Repo | `2026-05` – `2026-12` (v0.15.51) | https://github.com/cursor/plugins/tree/main/pstack | Official open-source home of `pstack` (22 playbooks, `/poteto-mode`, 24 engineering principle skills, `/statechart`, `/no-comments`, `/no-prose`, `/reframe`). |
| **`poteto/noodle`** | GitHub Repo + Docs | `2026-02-22` – `2026-03-19` | https://github.com/poteto/noodle · https://poteto.github.io/noodle/ | Go-based skill orchestration framework ("skills that run themselves") with LLM scheduling and worktrees. |
| **`poteto/brainmaxxing`** | GitHub Repo | `2026-02-27` | https://github.com/poteto/brainmaxxing | Markdown/Obsidian persistent memory vault & learning loop (`/reflect`, `/meditate`, `/ruminate`, `/plan`, `/review`) with 16 starter principles. |
| **`poteto/how`** | GitHub Repo | `2026-04-14` | https://github.com/poteto/how | Multi-subagent architecture explainer & design critique skill. |
| **`poteto/verification-skill-example`** | GitHub Repo | `2026-07-30` | https://github.com/poteto/verification-skill-example | Reference layout for a project-local verification skill paired with a ~30-file behavior-level feature map. |
| **`poteto.fyi` (Community Archive)** | Write-up / Archive | Updated `2026-12-10` | https://poteto.fyi/en/ | Unofficial primary-source field manual indexing her 8 X Articles, 39 X prompt threads, 10 talks/interviews, `pstack` skills, and timestamped metrics ledger. |
| **`no.lol` (Personal Blog)** | Blog/Site | `2014-09` – `2020-05` | https://www.no.lol/ | Lauren Tan's personal engineering blog covering TypeScript, Elixir, Ember, architecture, and leadership. |

---

## Chronological Source Catalog (Newest First)

---

### Late 2026 (October – December 2026): Codebase as Memory, Formal Verification, Inverse Trust Pyramid & Bot Teams

- **`2026-12-18`** · **Write-up** · *Lauren Tan (poteto): Grok Bot, React Compiler and pstack* (Ryan Han)
  - **URL:** https://www.ryanhan.ai/people/lauren-tan
  - **Summary:** Up-to-date third-party profile synthesizing Lauren's career arc across Meta (React Compiler), Cursor, and SpaceXSI (Grok Bot) alongside her core agentic engineering frameworks (`pstack`, lint-enforced guardrails, and formal verification).

- **`2026-12-17`** · **Write-up** · *Top 5 AI Software Development Trends of 2026* (Latent Space)
  - **URL:** https://latent.space/p/top-5-ai-dev-trends-2026/
  - **Summary:** Year-end industry synthesis from Latent Space highlighting Lauren Tan and Grok Bot's shift from interactive coding assistants to persistent, always-on AI coworkers and verification-first agent engineering.

- **`2026-12-16`** · **Podcast** · *Syntax #1064: Poteto's secret to quality AI Code / Stop writing markdown for your AI* (Scott Tolinski & CJ Reynolds, 28:46)
  - **URL:** https://www.youtube.com/watch?v=oUxt3qG3QvE (Show notes: https://syntax.fm/show/1064/stop-writing-markdown-for-your-ai)
  - **Summary:** Deep dive into shipping ~3,000 personal PRs a month without drowning in slop by treating the codebase itself as agent memory, stopping agents from writing unsolicited markdown, banning code comments, encoding context into directory structures and file names, and pairing TLA+/Lean formal verification with thoughts on future AI-first programming languages.

- **`2026-12-10`** · **Interview** · *Software factories, the future of engineering, and mindset with Lauren Tan* (Matt Palmer X Live Debate, 1:32:41)
  - **URL:** https://www.youtube.com/watch?v=7_kbBlaCQ9k
  - **Summary:** Wide-ranging live debate unpacking why "software factory" is a weasel word ("don't automate a bad loop"), how software engineering is shifting down the stack, the **Poteto Pyramid v2** (and why skills burn tokens), scaling verification with fuzzing and property-based UI tests, why they run 100% cloud agents, programming languages as agent harnesses, and cultivating taste via Ira Glass's "The Gap" and shipping at 85%.

- **`2026-12-10`** · **Write-up** · *Lauren Tan (`@poteto`) · Agent Engineering & Prompt Field Manual* (`poteto.fyi`, snapshot `2026-12-06`)
  - **URL:** https://poteto.fyi/en/ (Primary source ledger: https://poteto.fyi/en/sources/ · Metrics ledger: https://poteto.fyi/en/facts/)
  - **Summary:** Independently curated, citation-checked primary-source archive compiling all 8 of Lauren's 2026 X Articles, 39 verified prompt/principle X posts, 10 talks/interviews with timestamped takeaways, a breakdown of `pstack` v0.15.51, and an 8-pillar mapping of Andy Grove's *High Output Management* to AI agent fleets.

- **`2026-12-06`** · **X Thread** · *Centralized software factories are planned economies*
  - **URL:** https://x.com/poteto/status/2129382835240710394
  - **Summary:** Argues that centralized "software factories" behave like brittle planned economies and organizations should instead bet on individual excellence—giving high-taste, high-ownership engineers high-leverage tooling that unlocks extreme personal throughput.

- **`2026-12-05`** · **X Thread** · *`samwise`, the gardener bot for your codebase*
  - **URL:** https://x.com/poteto/status/2129302748898484386
  - **Summary:** Introduces `samwise`, a Grok Bot designed to run a recurring gardening routine (built on `pstack`) that continuously refactors a repository to be more deterministic, verifiable, and token-efficient for agents.

- **`2026-12-04`** · **GitHub Repo** · *`cursor/plugins` — `pstack` v0.15.51* (Latest release commit `aa9d1df`, maintained `2026-05` – `2026-12`)
  - **URL:** https://github.com/cursor/plugins/tree/main/pstack (User guide: https://github.com/cursor/plugins/blob/main/pstack/docs/guide/README.md)
  - **Summary:** The official open-source Cursor (and Claude Code-compatible) plugin encoding Lauren's complete engineering workflow: `/poteto-mode` routing across 22 task playbooks, 24 concise engineering-principle skills, `/statechart` (TLA+ and Lean 4), `/no-comments`, `/no-prose`, `/reframe`, `/correct`, `/interrogate`, `/swarm`, and multi-model role configuration via `/setup-pstack`.

- **`2026-12-04`** · **Write-up** · *Deep Dive on Grok Bot 1.0 (Latent Space Episode Brief)* (Ryan Han)
  - **URL:** https://www.ryanhan.ai/briefs/2026-12-04-latent-space-deep-dive-on-grok-bot-1-0-lauren-tan-matt-palmer-spacexsi
  - **Summary:** Structured summary of Lauren Tan and Matt Palmer's Latent Space appearance covering Grok Bot 1.0, skill optimization, blind model evaluations, and the transition from single-turn agents to persistent teammates.

- **`2026-12-03`** · **Podcast** · *Latent Space: Why AI Agents Are Turning Into Bots — Lauren Tan & Matt Palmer* (1:02:38; published `2026-12-03` PT / `2026-12-04` UTC)
  - **URL:** https://www.youtube.com/watch?v=wyM8cSv85hk
  - **Summary:** Explains how Grok Bot evolved into a teammate across Slack, apps, and live meetings; clarifies that <20% of the team's 11,000 monthly PRs are new features (the rest are bugs, polish, reliability, and performance); details blind multi-model skill evals (`SkillOpt`), a ~100-skill ceiling, why `pstack` will shrink or disappear as intent replaces code as the bottleneck, and rebuilding Cursor on the Dune architecture.

- **`2026-12-03`** · **X Thread** · *Audit all unstructured agent-facing text (four-step prompt)*
  - **URL:** https://x.com/poteto/status/2128595523787431957
  - **Summary:** Shares a ready-to-run four-step audit prompt that inventories every piece of unstructured agent-facing markdown in a repo (`AGENTS.md`, skills, rules, architecture docs) with byte sizes and systematically migrates enforceable rules into code/lints while deleting bloat.

- **`2026-12-03`** · **X Thread** · *Unstructured text in your codebase is a liability*
  - **URL:** https://x.com/poteto/status/2128593148456898836
  - **Summary:** Argues that nearly all unstructured prose living in a codebase is a net liability for agents and urges teams to run disciplined evals—warning they will be surprised how often deleting markdown improves agent performance.

- **`2026-12-02`** · **X Thread** · *Vocabulary is capability: you can only ask for what you can imagine*
  - **URL:** https://x.com/poteto/status/2128224903812006072
  - **Summary:** Demonstrates that precise domain vocabulary dramatically compresses intent and raises output quality when prompting agents, highlighting 12 high-leverage terms spanning games, UX, and distributed systems (*coyote time*, *hitstop*, *impact frame*, *perceived latency*, *optimistic UI*, *graceful degradation*, *progressive disclosure*, *information scent*, *linearizability*, *liveness*, *deadlock freedom*, *vacuously true*).

- **`2026-12-01`** · **X Thread** · *Convert routines to event-based ones*
  - **URL:** https://x.com/poteto/status/2127826975704088770
  - **Summary:** Recommends asking bots to convert cron/polling routines into event-driven triggers so they wake only when real work arrives—cutting token waste while improving response latency.

- **`2026-11-30`** · **X Thread** · *A worthwhile book for managing agents: High Output Management*
  - **URL:** https://x.com/poteto/status/2127525487660683349
  - **Summary:** Recommends Andy Grove's *High Output Management* as the best manual for managing AI agent fleets, citing limiting-step scheduling, managerial leverage, catching defects at the lowest-value stage, and paired throughput/quality indicators.

- **`2026-11-29`** · **X Thread** · *Sprinkle "empirical" into your prompts*
  - **URL:** https://x.com/poteto/status/2127183911050690606
  - **Summary:** Shares a tiny prompting cheat code—injecting *"be empirical"* or *"prove empirically"*—to push agents away from hand-wavy reasoning and toward running experiments, measurements, and real execution checks.

- **`2026-11-28`** · **X Thread** · *Prompts should feel a little delusional*
  - **URL:** https://x.com/poteto/status/2126754224843473374
  - **Summary:** Her most viral X post (~4.5M+ views), arguing that timid, incremental prompts yield timid results and that bold, near-"delusional" ambition in stating the desired end state unlocks far higher-quality agent engineering.

- **`2026-11-24`** · **X Thread** · *`/reframe`: when you know what you want but can't say it*
  - **URL:** https://x.com/poteto/status/2125029185379008573
  - **Summary:** Introduces the `pstack` `/reframe` skill (paired with `/sharpen`) to bridge the vocabulary gap—helping engineers surface the exact expert terminology and candidate problem framings when they have strong intuition but vague words.

- **`2026-11-20`** · **Interview** · *Grok Bot Q&A with Lauren Tan* (Matt Palmer, 1:26:32)
  - **URL:** https://www.youtube.com/watch?v=doLKqG8TefU
  - **Summary:** Launch-week Q&A covering Grok Bot 1.0 workflows (joining meetings, Slack team bots, Tailscale local MCP servers, per-bot usage diagnostics, merging/cutting routines) and her top reliability tip: store long-lived, stable behaviors in Git-versioned skills rather than letting them drift inside chat context.

- **`2026-11-18`** · **X Article** · *Automate Anything with Grok Bot*
  - **URL:** https://x.com/poteto/status/2123159537016533493 (Archive notes: https://poteto.fyi/en/articles/automate-anything-with-grok-bot/)
  - **Summary:** Teaches automation as a universal three-step discipline—define the real business end-state goal first, brain-dump the current process via voice dictation and iterate via restate-and-confirm rounds before executing, and explicitly encode tacit judgment, unique cross-system IDs, self-improving feedback channels, and event/scheduled routines.

- **`2026-11-14`** · **Talk** · *All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI* (AI Engineer CODE, 17:31)
  - **URL:** https://www.youtube.com/watch?v=O_zcc6Xl12g (Official transcript & chapters: https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
  - **Summary:** Flagship conference keynote using hard production numbers (11,000 team PRs/month, ~3,000 personal PRs/month, ~0.5% revert rate, ~1 stable release/day, ~70% of daily tokens spent on verification, 99% of comments banned) to argue that "mine" means the *environment*—building an inverted trust pyramid of enforceable Dune architecture, custom lints, runtime feature maps, and TLA+/Lean formal verification before ever talking about software factories.

- **`2026-11-14`** · **Podcast** · *Y Combinator (The Lightcone): The Rise Of AI Coworkers* (with Roman Ugarte, 1:00:06)
  - **URL:** https://www.youtube.com/watch?v=y1-9yeYLJUo
  - **Summary:** Details taking Grok Bot from first line of code to launch in seven weeks and lays out three AI-coworker design principles (organize work around bots, give each bot its own computer/identity/permissions, and let bots collaborate directly), including shipping an entire feature inside one 200-message Slack thread without opening Cursor as the bottleneck shifts from execution to product judgment.

- **`2026-11-14`** · **Write-up** · *Lauren Tan: 11,000 Agent PRs a Month, 0.5% Reverted* & *Roman Ugarte and Lauren Tan on Grok Bot's AI Coworkers* (TeamDay)
  - **URL:** https://www.teamday.ai/ai/lauren-tan-spacexsi-grok-bot-11000-agent-prs-lint-rules · https://www.teamday.ai/ai/roman-ugarte-lauren-tan-grok-bot-ai-coworkers-trust-ladder
  - **Summary:** Pair of structured third-party breakdowns analyzing Lauren's AI Engineer CODE keynote and YC Lightcone interview, distilling her lint-rule enforcement loops, verification-first review model, and trust ladder.

- **`2026-11-14`** · **X Thread** · *Don't ask whether to do it, come back with a demo*
  - **URL:** https://x.com/poteto/status/2121417335055831368
  - **Summary:** Highlights a high-agency engineering habit enabled by fast agents: stop debating hypothetically whether an idea is worth doing—build a tangible prototype or demo first and let empirical reality settle the discussion.

- **`2026-11-14`** · **X Thread** · *Quick fixes considered harmful*
  - **URL:** https://x.com/poteto/status/2121646643124809848
  - **Summary:** Warns that asking agents for the "smallest" or "quickest" patch degrades codebase health exponentially, because agents imitate existing code and replicate one harmless band-aid across the entire repository until technical debt compounds.

- **`2026-11-11`** · **Blog/Site** · *Introducing Grok Bot 1.0* (Grok / SpaceXSI official announcement)
  - **URL:** https://grok.com/news/grok-bot-1-0
  - **Summary:** Official launch post for Grok Bot 1.0—the always-on AI coworker platform Lauren helped engineer from first line to launch—documenting dedicated bot computers, Slack/meeting presence, routines, and team workflows.

- **`2026-11-08`** · **X Thread** · *State machine modeling plus flow chart prompt*
  - **URL:** https://x.com/poteto/status/2119521036660314339
  - **Summary:** Shares a copy-pasteable workflow combining `/create-formal-verification-skill` (one skill per subsystem to formally model state machines) with `/statechart` to visualize and audit critical user flows.

- **`2026-11-08`** · **X Thread** · *Distilling an implementation into a prompt*
  - **URL:** https://x.com/poteto/status/2119313623155888626
  - **Summary:** Illustrates how to compress a complex working subsystem (her `tibo.dog` AudioWorklet Game Boy-style synthesizer) into a high-density specification prompt that preserves architectural intent without noise.

- **`2026-11-06`** · **X Thread** · *You don't need a software factory, you need solid software engineering*
  - **URL:** https://x.com/poteto/status/2118613050462728659
  - **Summary:** Pushes back on "Software Factory" hype as empty marketing, emphasizing that reliable high-velocity agent output comes strictly from classic software engineering fundamentals and clean internal infrastructure.

- **`2026-11-05`** · **X Thread** · *The limits of formal methods, and how to layer them*
  - **URL:** https://x.com/poteto/status/2118416074601545968
  - **Summary:** Tempers hype around formal verification: TLA+ and Lean prove only that a model matches its specification, not that the production system is bug-free—so formal methods must be layered *alongside* empirical runtime and integration tests, never in place of them.

- **`2026-11-03`** · **X Thread** · *Adversarial reviews mostly waste tokens next to empirical and formal verification*
  - **URL:** https://x.com/poteto/status/2117437607940681849
  - **Summary:** Explains why she dialed back multi-model adversarial code reviews (`/interrogate`) in `pstack`: spending tokens on agents debating opinions yields far lower ROI than spending those same tokens on empirical runtime reproduction and formal verification.

- **`2026-11-01`** · **X Thread** · *`tibo.dog`: encoding constraints into file paths and lint*
  - **URL:** https://x.com/poteto/status/2117043478140276847
  - **Summary:** Case study from building `tibo.dog` (~1,150 PRs in 4 days): every time a bug or bad pattern appeared, she instructed the bot to write a lint rule banning it, encoded invariants directly into directory/file paths, and checked state logic with TLA+.

- **`2026-10-31`** · **X Thread** · *A guide to high quality bots and managing a bot team*
  - **URL:** https://x.com/poteto/status/2116576229319233596
  - **Summary:** Practical playbook for bot fleet hygiene—recommending a small roster of sharp, well-scoped bots over a noisy crowd, and introducing "Dr. Eggbot," her meta-bot dedicated to designing and refining other bots.

- **`2026-10-29`** · **X Thread** · *`/statechart` goes stable*
  - **URL:** https://x.com/poteto/status/2115880102601101414
  - **Summary:** Announces `/statechart` reaching stability in `pstack` v0.15.36 (later expanded with Lean 4 proof compilation on `2026-11-29`), enabling agents to abstractly model state machines and distributed protocols to uncover subtle concurrency bugs.

- **`2026-10-27`** · **X Thread** · *`tibot`, the read-only mention monitor*
  - **URL:** https://x.com/poteto/status/2115205951649423585
  - **Summary:** Demonstrates least-privilege bot design with `tibot`, a read-only X monitoring bot that tracks mentions and keywords into a concise sorted digest without write permissions or noisy spam.

- **`2026-10-26`** · **X Thread** · *yminsky's codebase advice for agents*
  - **URL:** https://x.com/poteto/status/2114626630429913383
  - **Summary:** Applies Yaron Minsky's classic Jane Street principle ("make illegal states unrepresentable") directly to AI coding: agents thrive on fast, unambiguous compiler feedback, and strong types enforce global invariants cheaply across the entire repo.

- **`2026-10-16`** · **X Thread** · *The inverse pyramid of trusting agents*
  - **URL:** https://x.com/poteto/status/2111133080526495985
  - **Summary:** Introduces the four-layer inverse trust pyramid ranked from highest to lowest leverage: (1) codebase improvements (architecture, types, lints), (2) automated & runtime verification harnesses, (3) agent skills & tooling, and (4) prompting/manual review.

- **`2026-10-15`** · **X Thread** · *`pstack` in ten seconds*
  - **URL:** https://x.com/poteto/status/2110757066709356851
  - **Summary:** Concise 10-second onboarding summary of `pstack`—run `/setup-pstack`, invoke `/poteto-mode`, and let the router select playbooks and principles as she continuously simplifies the skill set.

- **`2026-10-14`** · **X Thread** · *Make the agent name the principles it used*
  - **URL:** https://x.com/poteto/status/2110496830429839869
  - **Summary:** Notes that the most durable part of `pstack` is its tiny (10–20 line) engineering-principle skills—even as frontier models render procedural workflows obsolete—and recommends requiring agents to cite which principles guided their changes.

- **`2026-10-13`** · **X Thread** · *Writing is thinking, so never let agents write for you*
  - **URL:** https://x.com/poteto/status/2109885001584292091
  - **Summary:** Explains her strict rule against delegating writing (docs, essays, tweets, or human-authored prompts) to LLMs: writing forces clarity of thought, and outsourcing prose destroys the exact product and architectural judgment engineers still own.

- **`2026-10-13`** · **X Thread** · *Ban comments and weed them out with `/no-comments`*
  - **URL:** https://x.com/poteto/status/2110149626133438732
  - **Summary:** Makes the case for banning nearly all code comments and introducing `/no-comments` in `pstack`: because agents mimic local context, a single stale comment justifying a temporary hack acts like a virus that teaches future agents to write worse code.

- **`2026-10-12`** · **X Thread** · *Your codebase is memory*
  - **URL:** https://x.com/poteto/status/2109699980248408574
  - **Summary:** Rebuts fatalism about AI slop by framing the repository itself as the agent's true long-term memory—every file, convention, type signature, and lint rule either teaches future agents excellence or propagates decay.

- **`2026-10-12`** · **X Thread** · *Verification is the entrypoint into the agentic loop*
  - **URL:** https://x.com/poteto/status/2109436202554372476
  - **Summary:** States that the single highest-leverage first step toward reliable agent code is closing the verification loop so the agent can run, drive, and observe the application like a real user.

- **`2026-10-10`** · **X Thread** · *The catch-up prompt after running 16 Projects in parallel*
  - **URL:** https://x.com/poteto/status/2109024196760305861
  - **Summary:** Shares her daily coordination prompt for managing up to 16 parallel Cursor Projects (`/bro catch me up on everything since my last message`), demanding that every surfaced action item include sufficient context to act immediately.

- **`2026-10-08`** · **X Thread** · *Why volume matters*
  - **URL:** https://x.com/poteto/status/2108290818746528017
  - **Summary:** Addresses senior engineers' valid skepticism of PR counts: while LOC/PRs were poor human productivity metrics, extreme agent volume unlocks an entire tier of polish, micro-fixes, reliability hardening, and experimentation that previously never cleared the prioritization bar.

- **`2026-10-06`** · **X Thread** · *Two Team Bots for release and QA*
  - **URL:** https://x.com/poteto/status/2107527180263829827
  - **Summary:** Shows a real multi-bot Slack workflow pairing `sandcastle` (a release-manager bot) and `poteto` (an engineering/QA bot) to coordinate cutting, verifying, and shipping daily releases inside a shared channel.

- **`2026-10-04`** · **X Thread** · *`/correct`: stop micromanaging, fix the environment*
  - **URL:** https://x.com/poteto/status/2106542593656111276
  - **Summary:** Announces `/correct` in `pstack` v0.15.9 to break the habit of repetitive chat micromanagement—prompting the agent to diagnose *why* the environment permitted a recurring mistake and permanently harden the repo, lint, or skill against it.

- **`2026-10-02`** · **Podcast** · *Matt Pocock LIVE: Poteto (creator of `pstack`) on shipping 1,000's of PR's a month at SpaceX* (1:05:36; `2026-10-02` PT / `2026-10-03` UTC)
  - **URL:** https://www.youtube.com/watch?v=MN9dGgmLyso
  - **Summary:** Hour-long technical Q&A following up on her viral "2,500 PRs" talk—tracing her evolution from `poteto/noodle` to `pstack`, breaking down the trust ladder, deterministic verification CLIs, treating the environment as the real deliverable, and inner/outer loops that turn a bug report into an auto-merged PR.

---

### Mid 2026 (June – September 2026): Verification Loops, `pstack`, Cloud Agents & Grok Bot Launch

- **`2026-09-29`** · **X Thread** · *Have the agent restate your goal in its own words*
  - **URL:** https://x.com/poteto/status/2104744961904394699
  - **Summary:** Shares one of her highest-frequency prompts (`restate in your own words what you think my goals are and what the problem i'm trying to solve is`, formalized in `/in-your-own-words`) to compress messy voice dumps or Slack threads and catch misaligned intent in 10 seconds before a single line of code is written.

- **`2026-09-27`** · **Interview** · *Peter Yang: We Built Grok Bot. Here Are Our 14 Best Bots | Peng Zheng & Lauren Tan* (45:04)
  - **URL:** https://www.youtube.com/watch?v=xZ5TEaleUdg
  - **Summary:** Walks through 14 production work and personal bots used by Grok Bot's design and engineering leads—from a chief-of-staff router and multi-bot debate chats to a task-decomposing eng-lead bot and auto-merging pipelines—anchored on the rule: *"watch it first, correct it, encode it into a skill, then let go."*

- **`2026-09-26`** · **Talk** · *Perfology: How a SpaceX AI Engineer Builds a Team of AI Agents* (55:04)
  - **URL:** https://www.youtube.com/watch?v=7jeWwLvx0F0
  - **Summary:** Extended talk opening with a blunt thesis—AI should be a pair programmer, never a way to outsource thinking—and detailing the exact progression (`verification → skill → eval → cloud → refactor`) required to scale one engineer into a trustworthy agent team.

- **`2026-09-25`** · **X Article** · *Coding is dead, long live Coding*
  - **URL:** https://x.com/poteto/status/2103571281014861957 (Archive notes: https://poteto.fyi/en/articles/coding-is-dead-long-live-coding/)
  - **Summary:** Reflective follow-up to her January essay honoring engineers mourning hand-written code as a craft while arguing programming endures inside model weights, languages, and frameworks—and celebrating a new generation able to will ambitious software into existence through natural-language intent.

- **`2026-09-21`** · **Talk** · *here's how i shipped 2,500 PRs last month to production* (X Native Video, 38:02)
  - **URL:** https://x.com/poteto/status/2102050467505430555 (Archive notes: https://poteto.fyi/en/interviews/heres-how-i-shipped-2-500-prs-last-month-to-production/)
  - **Summary:** Her breakout 2026 talk (4.7M+ views; originally prepared for Cursor Compile London) walking end-to-end through the verification skills, feature maps, cloud agent loops, and codebase hardening that enabled shipping 2,500+ production PRs in a single month.

- **`2026-09-09`** · **X Article** · *The Complete Guide to `pstack` Pt. 2*
  - **URL:** https://x.com/poteto/status/2097732320606507506 (Archive notes: https://poteto.fyi/en/articles/the-complete-guide-to-pstack-pt-2/)
  - **Summary:** Tackles what to build *after* verification is solved: diagnosing the two primary agent failure modes (unclear intent and missing context) and using `/teach`, `/recall`, `/how`, `/why` (parallel multi-source research across git, issues, docs, chat, and observability), and `/architect` to build compressible mental models and plan in real code rather than abstract design docs.

- **`2026-09-08`** · **X Thread** · *Two core principles: attack the premise, test behavior not implementation*
  - **URL:** https://x.com/poteto/status/2097380152703615396
  - **Summary:** Highlights `pstack` v0.15.0 token-efficiency optimizations (3–11% session savings via tighter skill prose) alongside two foundational engineering principles: challenge flawed assumptions before coding and assert user-observable behavior rather than brittle internals.

- **`2026-08-31`** · **X Article** · *The Complete Guide to `pstack` Pt. 1*
  - **URL:** https://x.com/poteto/status/2094457600259842065 (Archive notes: https://poteto.fyi/en/articles/the-complete-guide-to-pstack-pt-1/)
  - **Summary:** Treats a project-local verification skill as critical infrastructure rather than an optional prompt: explains `/create-verification-skill`, picking debuggable stacks (CDP for Electron/web, simulators for iOS), building composable Ousterhout-style deep CLI levers (`--dry-run`, progressive-disclosure subcommands, actionable errors), and pairing them with Feature Maps and cloud parallelism for 100–1000x team leverage.

- **`2026-08-25`** · **Talk** · *Lauren Tan xAI Grokbot (Live Deck & Demo Workshop)* (59:41)
  - **URL:** https://www.youtube.com/watch?v=Cmoh-yR-usA
  - **Summary:** Full slide deck and live demo tracing her five-month journey from babysitting a single interactive agent to letting agents merge their own PRs via verification skills, feature maps, eval-driven skill maintenance, and Dune-style architecture that makes invalid code unrepresentable.

- **`2026-08-21`** · **Write-up** · *A deep dive into `pstack`* (Flavio Copes)
  - **URL:** https://flaviocopes.com/pstack/
  - **Summary:** Practical developer teardown of `pstack`'s structure—explaining `/poteto-mode` routing, verification-first playbooks, anti-slop discipline, and how to adopt the plugin across Cursor and Claude Code.

- **`2026-08-20`** · **X Thread** · *Every team needs a gardener*
  - **URL:** https://x.com/poteto/status/2090546476464451907
  - **Summary:** Argues that high-throughput agent teams need a dedicated "gardener" watching the incoming PR stream to catch structural smells—duplicated helpers, creeping lint suppressions, and boundary erosion—before they calcify into permanent codebase patterns.

- **`2026-08-13`** · **Interview** · *MTS: Are Agents About to Replace Software Engineering? | Lauren Tan and Roshan Sadanani* (28:41)
  - **URL:** https://www.youtube.com/watch?v=A63sedG-p5Q
  - **Summary:** Recorded on Grok Bot's initial launch day, demonstrating how Lauren's personal overnight bug-fixing bot ("Benny") inspired Grok Bot's core primitives—giving a bot an identity, its own computer, and scheduled routines backed by hard CI constraints.

- **`2026-08-13`** · **X Thread** · *Cloud agents plus a verification swarm*
  - **URL:** https://x.com/poteto/status/2087977008253071816
  - **Summary:** Declares local git worktrees dead in favor of cloud agents—explaining that giving each agent its own isolated computer makes massive parallel verification swarms practical and trustworthy.

- **`2026-07-30`** · **GitHub Repo** · *`poteto/verification-skill-example`* (★333)
  - **URL:** https://github.com/poteto/verification-skill-example
  - **Summary:** Canonical open-source reference template showing how to structure a project-local verification skill (`SKILL.md` for launch, doctor, drive, prove, cleanup) alongside a ~30-file behavior-level feature map—explaining why a structured feature map beats a stale wiki.

- **`2026-07-30`** · **X Thread** · *The verification skill and the feature map*
  - **URL:** https://x.com/poteto/status/2082874054483255805
  - **Summary:** Introduces `/create-verification-skill` and the Feature Map concept: giving agents a concise, maintainable index of every app behavior and exactly how to launch, control, and verify it end-to-end.

- **`2026-07-18`** · **Write-up** · *How to be like `@poteto`* (ThoughtfulBits)
  - **URL:** https://thoughtfulbits.ai/how-to-be-like-poteto
  - **Summary:** Community synthesis of Lauren's mid-2026 agentic engineering habits—focusing on verification-first loops, `pstack` adoption, and disciplined context management.

- **`2026-06-24`** · **X Article** · *Loops You Can Trust*
  - **URL:** https://x.com/poteto/status/2069824386283319343 (Archive notes: https://poteto.fyi/en/articles/loops-you-can-trust/)
  - **Summary:** Applies Andy Grove's breakfast factory to agent queues—identifying reproduction and verification as the limiting step ("the egg"), detailing CDP-driven app control (`/control-glass` for accessibility trees, screenshots, CPU/network throttling, and profiles), and arguing that parallelism without trustworthy evidence just creates more code to throw away.

- **`2026-06-12`** · **X Thread** · *Start with nothing and let rules grow out of failures*
  - **URL:** https://x.com/poteto/status/2065261102888575028
  - **Summary:** Advises newcomers to skip downloading mega-plugins or writing an upfront `AGENTS.md`: start empty, observe concrete failure modes in real sessions, codify repeating failures into minimal skills, and graduate them into deterministic lint rules whenever possible.

---

### Early 2026 (January – May 2026): Deepcoding, `brainmaxxing`, `noodle` & Cursor Onboarding

- **`2026-05-25`** · **X Article** · *How I Use Cursor*
  - **URL:** https://x.com/poteto/status/2058975157503570132 (Archive notes: https://poteto.fyi/en/articles/how-i-use-cursor/)
  - **Summary:** Explains her transition from Claude Code to Cursor (multi-model subagents, fast compaction, GUI orchestration) and frames an agent as a new hire with persistent amnesia: go depth-first before scaling breadth, treat every failure as a teaching moment, and use `/poteto-mode` to stop sycophantic agents from writing sprawling slop.

- **`2026-05-04`** · **GitHub Repo** · *`poteto/plugins`* (★654; active through `2026-10-27`)
  - **URL:** https://github.com/poteto/plugins
  - **Summary:** Fork and staging repository for Cursor's multi-plugin specification and official plugin catalog, where early versions of `pstack` (v0.7–v0.9, 15 playbooks) and companion Cursor workflow plugins (`cli-for-agent`, `orchestrate`, `continual-learning`, `thermos`) were developed and iterated.

- **`2026-04-14`** · **GitHub Repo** · *`poteto/how`* (★1,214)
  - **URL:** https://github.com/poteto/how
  - **Summary:** Standalone Cursor plugin/skill for explaining and critiquing complex software architecture—routing simple questions to a single agent while fanning complex cross-directory questions out to parallel explorer subagents reconciled by a synthesis agent and optional rubric-based critic.

- **`2026-02-27`** · **GitHub Repo** · *`poteto/brainmaxxing`* (★549)
  - **URL:** https://github.com/poteto/brainmaxxing
  - **Summary:** Lightweight persistent memory and self-improvement loop for Claude Code backed by a human-browsable Obsidian markdown vault, 16 starter engineering principles, and six skills (`/reflect`, `/ruminate`, `/meditate`, `/plan`, `/review`) plus startup/rebuild hooks—an important stepping stone before she later shifted from markdown vaults toward codebase-as-memory.

- **`2026-02-22`** · **GitHub Repo** · *`poteto/noodle`* & Documentation (★1,047; releases `v0.1.0`–`v0.1.5` `2026-03-02`–`03`, commits through `2026-03-19`)
  - **URL:** https://github.com/poteto/noodle (Docs: https://poteto.github.io/noodle/)
  - **Summary:** Open-source Go orchestration framework built around "skills that run themselves"—combining LLM-powered task scheduling, isolated git worktrees, a kitchen-brigade execution model, and a live web UI to automate planning, implementation, testing, and code review across CLI harnesses.

- **`2026-01-23`** · **X Article** · *Coding is Dead, Long Live Engineering*
  - **URL:** https://x.com/poteto/status/2014823103239749881 (Archive notes: https://poteto.fyi/en/articles/coding-is-dead-long-live-engineering/)
  - **Summary:** Argues that manual syntax typing is ending while *engineering* matters more than ever: the bottleneck has moved from model intelligence to context engineering (rules, skills, internal search tools, and architectural scars), using a Factorio analogy—stop clinging to your pickaxe and build the automation.

- **`2026-01-22`** · **X Article** · *deepcoding*
  - **URL:** https://x.com/poteto/status/2014257661035094246 (Archive notes: https://poteto.fyi/en/articles/deepcoding/)
  - **Summary:** Contrasts "vibecoding" (sketching only an end state and descending into an *Agony Pyramid* of post-hoc fixes in production) with **deepcoding**—front-loading high-signal architectural context and guidance at the top of the context window so agents don't grep technical debt into context and replicate bad patterns.

---

### 2024 – 2025: The React Compiler & Static Analysis Era (Meta)

- **`2025-10-16`** · **Blog/Site** · *React Conf 2025 Recap* (React Official Blog)
  - **URL:** https://react.dev/blog/2025/10/16/react-conf-2025-recap (Day 1 Keynote stream, `2025-10-07`: https://www.youtube.com/watch?v=zyVRg2QR6LA)
  - **Summary:** Official recap and keynote recording of React Conf 2025 (October 7–8, 2025), where Lauren Tan announced React Compiler v1.0 alongside compiler-powered ESLint rules and native build integrations.

- **`2025-10-07`** · **Blog/Site** · *React Compiler v1.0* (Co-authored by Lauren Tan, Joe Savona & Mofei Zhang)
  - **URL:** https://react.dev/blog/2025/10/07/react-compiler-1
  - **Summary:** Announces the stable 1.0 release of the React Compiler, emphasizing compiler-powered static analysis and lint rules (`eslint-plugin-react-hooks`) that catch subtle violations of the Rules of React automatically—an approach directly mirrored in her 2026 push to encode AI guardrails in compilers and linters.

- **`2025-04-21`** · **Blog/Site** · *React Compiler RC* (Co-authored by Lauren Tan & Mofei Zhang)
  - **URL:** https://react.dev/blog/2025/04/21/react-compiler-rc
  - **Summary:** Details the React Compiler release candidate, unifying ESLint diagnostics into `eslint-plugin-react-hooks` and hardening compiler inference so teams can rely on mechanical verification rather than manual memoization discipline.

- **`2024-10-21`** · **Blog/Site** · *React Compiler Beta Release* (Authored by Lauren Tan)
  - **URL:** https://react.dev/blog/2024/10/21/react-compiler-beta-release
  - **Summary:** Announces the public Beta of the React Compiler with incremental adoption pathways, library-author guidance, and backwards-compatible runtime support—reflecting her recurring engineering theme of safe, incremental migration over big-bang rewrites.

- **`2024-05-15`** *(YouTube upload `2024-07-25`)* · **Talk** · *Forget About Memo | React Conf 2024* (33:21)
  - **URL:** https://www.youtube.com/watch?v=lvhPq5chokM (Conference recap, `2024-05-22`: https://react.dev/blog/2024/05/22/react-conf-2024-recap)
  - **Summary:** Technical deep dive into how the React Compiler analyzes JavaScript control-flow graphs to automate fine-grained memoization without manual `useMemo`/`useCallback`, illustrating her career-long preference for lifting repetitive, error-prone engineering work into automated static tooling.

---

### 2015 – 2020: Pre-AI Foundations (`no.lol` & Open Source)

*Selected foundational essays and projects that clearly foreshadow Lauren's modern AI-era engineering principles.*

- **`2020-05-11`** · **Blog/Site** · *This Time Is Different* (`no.lol`)
  - **URL:** https://www.no.lol/2020-05-11-this-time-is-different/
  - **Summary:** Critiques the recurring "clean slate / best practices" illusion in software engineering, favoring pragmatic iteration, clear constraints, and humility about complexity—an early precursor to her *"start with nothing and let rules grow out of failures"* rule.

- **`2019-12-27`** · **Blog/Site** · *Type Narrowing in TypeScript* (`no.lol`)
  - **URL:** https://www.no.lol/2019-12-27-type-narrowing/
  - **Summary:** Deep dive into leveraging TypeScript's type system to eliminate invalid runtime branches statically—the exact foundation behind her 2026 advocacy for strong types and making illegal states unrepresentable for coding agents.

- **`2019-03-09`** · **Blog/Site** · *#1 Should I Become a Tech Lead?* (`no.lol`)
  - **URL:** https://www.no.lol/2019-03-09-should-i-become-a-tech-lead/
  - **Summary:** Examines technical leverage, delegation, and moving from individual code output to multiplying a team's effectiveness—mental models she later transferred directly to managing multi-agent fleets.

- **`2018-02-26`** · **Blog/Site** · *An Engineer's Guide to Communication* (`no.lol`)
  - **URL:** https://www.no.lol/2018-02-26-an-engineers-guide-to-communication/
  - **Summary:** Breaks down clear, concise, high-context technical writing and communication—foreshadowing her 2026 rules around *"writing is thinking"*, unslopped briefings, and precise problem statements.

- **`2017-03-15`** *(continuously maintained through `2026-12`)* · **GitHub Repo** · *`poteto/hiring-without-whiteboards`* (★54,456)
  - **URL:** https://github.com/poteto/hiring-without-whiteboards
  - **Summary:** Her landmark community directory advocating practical, real-world engineering evaluation over artificial algorithmic trivia—mirroring her later insistence on empirical, behavior-level verification over synthetic proxy checks.

- **`2016-08-12`** · **Blog/Site** · *Rise From the Ashes — Incremental APIs With Phoenix* (`no.lol`)
  - **URL:** https://www.no.lol/2016-08-12-rise-from-the-ashes-incremental-apis-with-phoenix/
  - **Summary:** Demonstrates strangler-fig style incremental API replacement (`poteto/terraform`), showing her long-standing commitment to safe, verifiable, incremental system migrations.

- **`2015-04-10`** · **Blog/Site** · *The Importance of Being Experience First* (`no.lol`)
  - **URL:** https://www.no.lol/2015-04-10-the-importance-of-being-experience-first/
  - **Summary:** Early manifesto for putting end-user feel and product experience ahead of internal implementation details—a principle directly encoded a decade later as `principle-experience-first` inside `pstack`.

---

## Verification Notes

- All YouTube upload dates, video durations, channel names, and titles were verified directly against live YouTube metadata (`2026-12-20`). Duplicate community re-uploads of the same workshop/talk were deduplicated in favor of canonical/earliest recordings.
- All GitHub repository dates, star counts, and `pstack` v0.15.51 skill inventories were verified directly against the GitHub API (`2026-12-20`).
- All 8 X Articles and 39 X prompt/principle threads were cross-verified against the primary-source URL ledger captured on [`poteto.fyi/en/sources/`](https://poteto.fyi/en/sources/) (`2026-12-06` snapshot) and supplemented with newer December 2026 podcasts and live streams (`2026-12-10` Matt Palmer debate, `2026-12-16` Syntax #1064).
