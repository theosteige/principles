# Boris Cherny (`@bcherny`) — Modern Software Engineering Principles & Source Catalog

> **Scope & Recency:** Dated, reverse-chronological catalog of the places **Boris Cherny** ([`@bcherny`](https://x.com/bcherny) · [GitHub](https://github.com/bcherny) · [`borischerny.com`](https://borischerny.com/)) explains how he builds good software. He created **Claude Code** at Anthropic, was previously a principal engineer at Meta (Facebook Groups, Instagram, code quality), and wrote O'Reilly's *Programming TypeScript*.
>
> **Last Updated:** `2026-12-23` · **Total Cataloged Sources:** 103 entries (essays, X threads, talks, podcasts, Hacker News comments, repos, and a few third-party write-ups).
>
> **Read the dates.** Boris changes his advice when the model changes, and he says so openly. Several of his most-shared tips from early 2026 are ones he has since dropped. See [Advice That Expired](#advice-that-expired).

---

## Executive Overview

### Core Modern Engineering Principles

1. **Give the agent a way to check its own work.** This is the one tip he has repeated without change from May 2025 to December 2026. He means more than unit tests, lint and types: can the agent *run the thing*, in a browser, a simulator, or a container with the service up? He puts the gain at 2–3x quality, and it is what lets agents run for hours unattended. His current form is a `verify` skill checked into the repo.
2. **Do the simple thing that works.** Memory is a text file. Search is `grep`, after a vector database was tried and dropped. The first Claude Code had two tools. He warns that very senior engineers who join the team tend to over-engineer at first.
3. **Never bet against the model; treat scaffolding as temporary.** He keeps Rich Sutton's *The Bitter Lesson* framed on his wall. Prompts, tools, modes and custom agents buy perhaps 10–20%, and the next model often wipes that out. So delete them at each release and add a line back only after you see the model stumble repeatedly. The team cut about 80% of Claude Code's system prompt for Opus 5.
4. **Automate the class of problem, not the instance.** At Meta he tallied his code-review comments in a spreadsheet and wrote a lint rule once an issue came up three or four times. Today the same instinct becomes lint rules, CI steps, skills, routines and loops: "automating entire types of busywork rather than solving them one off."
5. **Find the bottleneck, remove it, then find the next one.** Writing code was first, then code review, then security review, then CI and deciding what to build. Each step needs new guardrails before the next, and tokens alone do not move you forward.
6. **Hold AI-written code to the same bar or a higher one.** Throwaway prototypes can be a black box. Production code needs lint, types, tests, end-to-end checks, fuzzers, and automated code and security review, plus continuous cleanup of dead code and duplicate abstractions.
7. **Define the problem before the solution, and expect to be wrong.** His six-step loop: understand what you know, gather what you don't, define the problem, choose a clear and simple approach, set a goal, act with urgency, then revise when new data arrives. The failures he sees most are a vague problem and an approach that is not simple.
8. **Follow latent demand, prototype cheaply, and throw most of it away.** People only do what they already want to do, so watch how they misuse your product and build for that. Build working versions instead of writing specs; most of his ideas are bad and he does not know which until he tries them.
9. **Give goals, not steps.** Say what you want, how you will know it worked, and how hard to try. Treat the model like a capable coworker, and ask for something bigger than you think it can do.
10. **Be a generalist who talks to users.** Coding was only ever part of engineering. As it gets cheaper, the value moves to asking the right question, product sense, and knowing the domain.

---

### Advice That Expired

The most useful thing about a dated catalog of Boris is seeing which advice lasted.

| Topic | What he said then | What he says now | Verdict |
| :--- | :--- | :--- | :--- |
| **Verification** | `2025-05-22`: give it a tool to check its work and it will iterate | `2026-12-23`: "might be the one tip that is still as relevant today as it was a year ago" | **Lasted** |
| **Lint rules from repeated feedback** | Meta era, described `2025-12-15` | `2026-07-15` and `2026-12-20`: same habit, now written by Claude | **Lasted** |
| **Plan mode** | `2025-12-13`: "easily 2-3x's results for harder tasks." `2026-02-19`: about 80% of his sessions | `2026-09-25`: "plan mode was useful, and is no longer useful" | **Expired** (he dropped it around Opus 4.7–Fable) |
| **Detailed prompts and specs** | `2026-01-31`: "Write detailed specs and reduce ambiguity" | `2026-12-23`: high-level goal, "not too prescriptive" | **Expired** |
| **`CLAUDE.md`** | `2025-12-13`: add to it several times a week | `2026-07-27`: delete it every six months and re-add only what is needed. `2026-12-23`: also document product, design and security principles in the repo | **Changed:** keep it short, and keep pruning |
| **Custom subagents** | `2026-01-02`: used `code-simplifier` and `verify-app` regularly | `2026-12-20`: hand-defined roles have been "bitter lessoned"; let the model assemble agents | **Expired** |
| **Permissions** | `2026-01-02`: hand-kept allowlist | `2026-05-24` onward: auto mode for everything, because people stop reading prompts | **Replaced** |
| **Parallel work** | `2026-01-31`: 3–5 worktrees, "the single biggest productivity unlock" | `2026-12-23`: cloud plus Projects, because juggling tabs "fragments your attention" | **Replaced** |
| **Reading the code** | `2026-02-19`: "I do look at the code." `2026-09-11`: reads diffs for critical code | `2026-12-20`: stopped "maybe six months ago," but "it depends on the domain" | **Changed**, and only safe with the guardrails in principle 6 |

---

### Boris vs. Lauren Tan (`@poteto`)

For readers coming from [`Poteto.md`](./Poteto.md). Dates link the claim to an entry in each catalog.

| Question | Boris | Lauren | Same? |
| :--- | :--- | :--- | :--- |
| What matters most? | Verification (`2026-12-23`) | Verification is the limiting step (`2026-06-24`) | **Agree** |
| The agent repeats a mistake. What do you do? | Fix the system: lint rule, CI step, skill (`2026-07-15`) | `/correct`: fix the environment (`2026-10-04`) | **Agree** |
| Worktrees or cloud? | Cloud (`2026-12-23`) | Cloud (`2026-08-13`) | **Agree** |
| Let AI write your prose? | No: "I do all of my writing by hand, since it helps me think" (`2026-09-06`) | No: writing is thinking (`2026-10-13`) | **Agree** |
| Adversarial AI review? | "An incredibly powerful tool" for design, usability and context bugs (`2026-08-11`) | Mostly wastes tokens next to empirical and formal checks (`2026-11-03`) | **Disagree** |
| Prose in the repo? | Encode domain knowledge in comments, skills, `CLAUDE.md`, `docs/PRODUCT.md`, `docs/SECURITY.md`; prune often (`2026-07-15`, `2026-12-23`) | A liability: ban most comments, move rules into types, lint and paths (`2026-12-03`) | **Partly disagree** |
| Formal methods? | Lean and TLA+ find real bugs (`2026-09-22`), but are "an artifact of the world today" (`2026-12-20`) | A lasting layer beside runtime checks (`2026-11-05`) | **Agree now, differ on the future** |

---

### Start Here

A short route through the catalog, in order:

1. [*How I use Claude Code today*](https://x.com/bcherny/status/2135821781680509089) (`2026-12-23`): twelve short posts, his current practice.
2. [*I am often wrong*](https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html) (`2026-09-19`): one page on how he approaches any problem.
3. [Automation and domain knowledge](https://x.com/bcherny/status/2077460395279692197) (`2026-07-15`): his best single piece on why lint rules, CI and skills matter more now.
4. [*We Cut 80% of Claude Code's Prompt*](https://www.youtube.com/watch?v=qyPCVqFUyDo) (`2026-07-27`, 36 min): deletion, ablation and verification.
5. [*Building Claude Code*](https://www.youtube.com/watch?v=julbw1JuAz0) (`2026-03-04`, 98 min): the most engineering detail; watch from `0:40:42` for code review and lint rules.
6. [Lex Fridman #507](https://www.youtube.com/watch?v=Ghu6Od2nCuA) (`2026-12-20`, 154 min): watch from `1:07:46` for scaffolding and `2:09:29` for simplicity.
7. [Ryan Peterman](https://www.youtube.com/watch?v=AmdLVWMdjOk) (`2025-12-15`, 85 min): the pre-AI engineering habits underneath all of it.

---

### Evolution of His Thinking & Tooling

| Era | Context | Core Mental Model | How He Worked | Key Shift |
| :--- | :--- | :--- | :--- | :--- |
| **2017–2024** | Open source, Meta | Types as design; simple tools; automate your own review comments | By hand; top 1% of Instagram engineers by code output while in Japan | Type signatures matter more than the implementation. |
| **Feb–Aug 2025** (Sonnet 3.7, Claude 4) | Claude Code launches | Thin wrapper over the model; agentic search over RAG | Asks for a plan first; still hand-writes hard parts in an IDE | Code is "no longer precious." |
| **Sep 2025–Mar 2026** (Opus 4.5, 4.6) | Opus 4.5 writes 100% of his code | Verification, plan mode, a shared `CLAUDE.md` | 5 terminal tabs plus web sessions; uninstalls his IDE in November | From typing code to directing it. |
| **Apr–Aug 2026** (Opus 4.7–5, Fable 5) | Code review and security become the bottlenecks | Loops prompt the agent; delete the scaffolding | Auto mode, `/loop`, routines, mostly from his phone | From prompting to writing loops. |
| **Sep–Dec 2026** (Opus 5.5, 5.6, Fable 5.2) | "Software singularity" | Goals, guardrails and product principles; the limit is imagination | 95% Projects, 5% Slack, all in the cloud | From managing sessions to stating outcomes. |

---

### Quick Reference: Primary Hubs

| Resource | Type | Active Dates | URL | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`borischerny.com`** | Blog | `2012` – `2026-12-21` | https://borischerny.com/ | Essays. Two from 2026 are essential. |
| **`@bcherny` on X** | X | `2025-12` – `2026-12-23` | https://x.com/bcherny | His main channel for practice and opinions. |
| **`bcherny` on Hacker News** | Comments | `2010` – `2026-11-17` | https://news.ycombinator.com/threads?id=bcherny | Reasoning and admissions he does not post elsewhere. |
| **`anthropics/claude-plugins-official`** | GitHub Repo | `2025-11-20` – `2026-12` | https://github.com/anthropics/claude-plugins-official | Official plugins, including the team's `code-simplifier`. |
| **Claude Code best practices** | Docs | `2025-04-18` – present | https://code.claude.com/docs/en/best-practices | Living successor to the guide he wrote in 2025. |
| **`howborisusesclaudecode.com`** | Community archive | `2026-01` – `2026-12` | https://howborisusesclaudecode.com/ | Unofficial, searchable collection of 154+ tips by Boris and teammates. |

---

## Chronological Source Catalog (Newest First)

X and Hacker News dates are UTC. Timestamps are `h:mm:ss`.

---

### Late 2026 (September – December 2026): Goals, Guardrails & the Software Singularity

- **`2026-12-23`** · **X Thread** · *This is how I use Claude Code today* (12 tips)
  - **URL:** https://x.com/bcherny/status/2135821781680509089
  - **Summary:** His first full setup update in almost a year, and the best statement of his current practice: work in Projects and in the cloud, use auto mode, give Claude a way to check its work, run maintenance routines, and state goals instead of steps. New advice is to keep product principles, design principles and threat models in the repo (`docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`) and to ask for work you think is too hard.

- **`2026-12-21`** · **Blog/Site** · *We are entering the software singularity*
  - **URL:** https://borischerny.com/ai/2026/12/21/software-singularity.html (Data and code: https://github.com/bcherny/universe-of-programs-over-time)
  - **Summary:** Argues that software is becoming faster to build than to plan, so the hard work moves to "articulating what should be built: the product problem, the high level system design, the process for verifying assumptions." Describes repeatedly removing bottlenecks, treating each failure as a test case to automate away (including a bug of his own that passed every human and automated check), and giving up long-term roadmaps.

- **`2026-12-20`** · **Podcast** · *Lex Fridman #507: Anthropic, Claude, Claude Code, AI Agents & the Future of Programming* (with Katelyn Lesse, 2:33:49)
  - **URL:** https://www.youtube.com/watch?v=Ghu6Od2nCuA (Transcript with speaker labels: https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/)
  - **Summary:** His most complete recent interview. Covers deleting scaffolding as models improve [1:07:46], when to stop reading code (only once the automated check "outperform[s] what a human engineer would have done") [1:11:55], turning review comments into lint rules [1:53:44], and why memory is text files and search is grep: "we do the simple thing that works" [2:10:02]. He also admits he was late on a desktop app because he did not listen to users [1:27:44].

- **`2026-12-17`** · **X Post** · *Tech Credit*
  - **URL:** https://x.com/bcherny/status/2133385146942529738
  - **Summary:** Names a new tradeoff that is "the opposite of tech debt": deferring work because a model a month or two away will do it better and faster. He gives the generous reading (engineering time has a rising opportunity cost) and the ungenerous one (engineers are getting lazier).

- **`2026-12-09`** · **Essay** · *I Built Claude Code. Here's Where I Think A.I. Is Headed* (The New York Times)
  - **URL:** https://www.nytimes.com/2026/12/09/special-series/boris-cherny-future-claude.html (His announcement: https://x.com/bcherny/status/2130776914809979363)
  - **Summary:** First-person essay for a general audience on AI coding, the printing press and his grandfather's punch cards. *Paywalled: not read in full for this catalog; described from his own post and secondary coverage. Likely more about society than engineering practice.*

- **`2026-11-23`** · **X Thread** · *A year after Opus 4.5: shipping PRs hasn't caught up*
  - **URL:** https://x.com/bcherny/status/2124961485801836573
  - **Summary:** Presents merging as the next bottleneck after coding, and splits it into three automated jobs: review for bugs, stewarding (fixing checks and comments), and approval within a policy. His rollout advice is to start with one repo and run approvals in observe mode until you trust them.

- **`2026-11-15`** · **Write-up** · *Meet the miso-making engineer behind Anthropic's biggest hit product* (CNN)
  - **URL:** https://www.cnn.com/2026/11/15/tech/anthropic-claude-code-boris-cherny
  - **Summary:** Profile with light engineering content. The useful thread is a career-long habit of testing with real users, from showing features to cafeteria workers at Meta to answering Claude Code users on X.

- **`2026-11-14`** · **Hacker News** · *On Projects, coordinators and attention*
  - **URL:** https://news.ycombinator.com/item?id=50492893 (Follow-up on cost and autonomy: https://news.ycombinator.com/item?id=50493125)
  - **Summary:** Explains why he moved from many parallel sessions to one coordinator that delegates: switching between agents fragments your attention. He adds an important limit: "Not every kind of work needs parallelization. This kind of single threaded focus remains really important."

- **`2026-11-07`** · **Hacker News** · *The real threat model is human attention*
  - **URL:** https://news.ycombinator.com/item?id=50408580 (Related: https://news.ycombinator.com/item?id=50408126)
  - **Summary:** After building allowlists, static analysis and injection monitoring, the team concluded that a person approving many commands gets tired and approves a bad one, so a classifier does an order of magnitude better. He also reminds readers to keep secret scanning on whatever agent they use.

- **`2026-10-16`** · **X Post** · *I could not imagine being productive without Claude Code Review*
  - **URL:** https://x.com/bcherny/status/2111158313463525518
  - **Summary:** Calls automated review on every PR "a piece of the secret sauce" that lets the team move faster while raising the quality bar.

- **`2026-10-15`** · **Write-up** · *How the Claude Code team does code review* (Addy Osmani, Morgan Westlee Lunt & Qing Wang, claude.dev)
  - **URL:** https://claude.dev/blog/solving-code-review-at-anthropic/
  - **Summary:** Not written by Boris, but he links to it as the detailed version of his review process. It replaces the question "did a human read the code?" with what could go wrong with a change and which check, automated or human, should catch it. It then walks through the layers: self-verification, CI, parallel bug-finding agents whose findings are voted on by verifiers, security review, risk-based human approval, flags and fast rollback. Reports merged PRs more than doubling from June to September while the reverted share fell by more than 40%.

- **`2026-10-10`** · **X Post** · *Goal, measurement, effort*
  - **URL:** https://x.com/bcherny/status/2109027327569203687
  - **Summary:** His compact recipe for optimization work: give the model a goal ("Make p95 ci time <10 mins"), a way to measure the result, and a sense of how hard to try. "This pretty much works for most things."

- **`2026-10-06`** · **X Post** · *Talk to Claude the way you would a coworker*
  - **URL:** https://x.com/bcherny/status/2107565388250874193
  - **Summary:** "There's no secret to prompting." Phrasing mattered in the Sonnet 3.5 days; now communicate what you want, how much effort to spend, and how the model should verify that it did the right thing.

- **`2026-09-26`** · **Talk** · *Computer History Museum: Boris Cherny on AI's Past, Present, and Future* (with David C. Brock, 1:11:57; recorded `2026-09-23`)
  - **URL:** https://www.youtube.com/watch?v=djDt8J2_YVs (Museum write-up: https://computerhistory.org/blog/in-conversation-with-boris-cherny-creator-of-claude-code/)
  - **Summary:** Best source for his view that building on models is empirical, "more like a social science," and that intuition from deterministic systems misleads you [0:17:25, 0:52:39]. Tells the origin of auto mode: people approved planted dangerous commands so often that prompts were "security theater" [0:44:28].

- **`2026-09-25`** · **Hacker News** · *Plan mode is dead*
  - **URL:** https://news.ycombinator.com/item?id=49850929
  - **Summary:** The inventor of plan mode agrees it "was useful, and is no longer useful." It was only ever a reminder in the prompt, planning has become interactive, and for complex diffs he now asks for diagrams or interactive demos, attached to the PR so people and future agents have the context.

- **`2026-09-25`** · **X Post** · *Tag writes more than 50% of my PRs*
  - **URL:** https://x.com/bcherny/status/2103538666597691552
  - **Summary:** Shares real standing prompts, such as reproducing every bug in a channel end to end before opening a fix, or generating about 100 hypotheses for odd data and testing each one. Good examples of goals paired with verification.

- **`2026-09-22`** · **X Post** · *Formally verifying the Claude Agent SDK with Lean*
  - **URL:** https://x.com/bcherny/status/2102543349102338309
  - **Summary:** A couple of short prompts led to 16 PRs fixing bugs and race conditions. He combines Lean and TLA+ to examine data flow, concurrency and state without knowing either language well.

- **`2026-09-19`** · **Blog/Site** · *I am often wrong*
  - **URL:** https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html (His replies: https://news.ycombinator.com/item?id=49782307)
  - **Summary:** The note he gave his team on how he solves almost any problem: understand, gather, define the problem, define a clear and simple approach, set a goal, act with urgency, and repeat when new data arrives. The two failures he sees most are an undefined problem and an approach that is not clear and simple.

- **`2026-09-17`** · **X Post** · *I stopped managing sessions*
  - **URL:** https://x.com/bcherny/status/2100669598995816511
  - **Summary:** Describes moving from juggling sessions to sending thoughts as they come and letting the project split them into threads. A follow-up explains why the team evolved an existing concept instead of adding a new one for users to learn (https://x.com/bcherny/status/2100676802008248438).

- **`2026-09-11`** · **X Post** · *Your job is to hold the bar on code quality* (open reply to an engineer)
  - **URL:** https://x.com/bcherny/status/2098217573276131577 (Context: https://x.com/bcherny/status/2098217571153838124)
  - **Summary:** His clearest rule on quality. Throwaway code with a small blast radius can be a black box; "production code written by Claude should have a higher bar than if it was written by a human," backed by lint rules, tests, fuzzers, reviews and automated refactoring. "Without these, you can end up with a mess."

- **`2026-09-11`** · **X Post** · *Black boxes with property-based tests; reading critical diffs*
  - **URL:** https://x.com/bcherny/status/2098210282464247871 · https://x.com/bcherny/status/2098210496109572123
  - **Summary:** Two short replies that show where he draws the line. The terminal renderer is a black box he does not understand, held in place by "a ton of property-based tests and benchmarks"; code that is critical still gets its diffs read.

- **`2026-09-06`** · **Hacker News** · *I do all of my writing by hand*
  - **URL:** https://news.ycombinator.com/item?id=49588034
  - **Summary:** He uses an LLM for all his code but none of his prose, "since it helps me think." Explains why code details matter less now: guardrails built up over years let engineers think a level or two higher.

---

### Mid 2026 (May – August 2026): Loops, Auto Mode & Removing Bottlenecks

- **`2026-08-23`** · **X Post** · *"Coding is solved" vs. engineering* (reply to Matt Pocock)
  - **URL:** https://x.com/bcherny/status/2091589188298891264 (Definitions: https://x.com/bcherny/status/2091636827727986748)
  - **Summary:** The careful version of a line that is often quoted out of context. Coding is writing code, engineering is everything else; his claim covers his own kind of code, not world-class compiler work, and "Claude's code is not perfect. It has bugs and inefficiencies."

- **`2026-08-13`** · **X Post** · *Claude maintains our apps*
  - **URL:** https://x.com/bcherny/status/2088014489438621990
  - **Summary:** Concrete automated maintenance: a crash fuzzer, a duplicate-abstraction unifier, a dead-code remover that adds logging before it deletes, and an "abstraction police." Of 388 PRs opened, 180 merged after AI and human review, and routines get tuned when they miss.

- **`2026-08-11`** · **X Post** · *LLM bugs are different now; use adversarial review*
  - **URL:** https://x.com/bcherny/status/2087284684103537011
  - **Summary:** Bugs have moved from off-by-ones to system design, usability and missing context. He calls adversarial code review "an incredibly powerful tool to catch many of these kinds of bugs," for example testing every edge case in a simulator. Contrast with Lauren Tan's `2026-11-03` post.

- **`2026-08-09`** · **X Post** · *Prompt injection, and why you layer defenses*
  - **URL:** https://x.com/bcherny/status/2086520950259118464 (Layering: https://x.com/bcherny/status/2085860677990883454)
  - **Summary:** Explains prompt injection plainly and claims near-zero success in practice, but only by stacking model training, input probes and a classifier that checks intent. The lesson that transfers is defense in depth. The result itself is Anthropic's own claim and is specific to these models.

- **`2026-08-02`** · **Write-up** · *Boris Cherny on Trying to Get Claude Code to Rewrite the Claude App* (Daring Fireball)
  - **URL:** https://daringfireball.net/linked/2026/08/02/cherny-claude-swift
  - **Summary:** John Gruber transcribes and critiques the Swift-rewrite example from the YC talk. A useful counterpoint: pixel-perfect verification only proves that you copied the original design.

- **`2026-07-29`** · **Podcast** · *AMD Advanced Insights S3 E4: Agentic AI and the Future of Software Development* (with Mark Papermaster, 41:32)
  - **URL:** https://www.youtube.com/watch?v=eQ6tb7j3Z2U
  - **Summary:** For leaders more than coders. Use the model as the coordinator instead of scripting deterministic workflows [0:09:50], remove one bottleneck at a time [0:14:24], judge spending by its return before you optimize cost [0:25:06], and prefer a model that pushes back [0:32:48].

- **`2026-07-27`** · **Talk** · *We Cut 80% of Claude Code's Prompt* (YC Startup School with Diana Hu, 35:51)
  - **URL:** https://www.youtube.com/watch?v=qyPCVqFUyDo
  - **Summary:** The best source on deletion as an engineering method. Remove the whole system prompt and add it back line by line to measure each line [0:05:42]; delete your `CLAUDE.md`, skills and hooks every six months [0:06:45]; and re-add an instruction only when the model repeatedly stumbles [0:07:45]. Also covers verification for hard tasks [0:22:02] and routines that maintain the codebase [0:27:36].

- **`2026-07-20`** · **Podcast** · *Bloomberg Odd Lots: The Creator of Claude Code on the Hottest Piece of Software in the World* (1:10:09)
  - **URL:** https://www.youtube.com/watch?v=7C_IHWkHKmU
  - **Summary:** Clear explanation for non-specialists of why a feedback loop matters more than a better first attempt [0:21:24]. Also: there are many shades between code that works and code that is good [1:03:43], and types and static analysis help weaker models most [0:50:56].

- **`2026-07-17`** · **X Thread** · *Steps of AI Adoption*
  - **URL:** https://x.com/bcherny/status/2077929379661844559 (Full map: https://claude.ai/code/artifact/bfdfaef9-bc62-4dfe-ba9e-c58a26c9accf)
  - **Summary:** Four stages he sees teams pass through. "Tokens aren't enough to move you forward": each step means finding the next bottleneck and building the next guardrail. To measure return, ask whether you would have spent engineering time on the work anyway.

- **`2026-07-15`** · **X Post** · *Automation and encoding domain knowledge as infrastructure*
  - **URL:** https://x.com/bcherny/status/2077460395279692197
  - **Summary:** Essay-length and essential. The best engineers always automated their own work, and it matters more now for three reasons: it speeds up every agent, it moves work from tokens into code, and it lets newcomers contribute. PRs rejected because the author did not know the right framework or pattern "are failures of automation."

- **`2026-07-08`** · **X Thread** · */checkup*
  - **URL:** https://x.com/bcherny/status/2074997570317779038
  - **Summary:** A maintenance command that shows what he thinks goes stale: unused skills and MCPs, duplicated `CLAUDE.md` lines, one large root file that should be split into nested ones, and slow hooks.

- **`2026-07-07`** · **Interview** · *Nippon TV News: The head of Claude Code on AI now and next* (English answers, Japanese broadcast, 16:50)
  - **URL:** https://www.youtube.com/watch?v=igNeE7eLQBg
  - **Summary:** For a general audience, but useful if you are learning. He calls teaching "one of the most powerful uses of AI" and describes the learning output style, which walks you through writing the code instead of writing it for you [0:10:24].

- **`2026-07-02`** · **Interview** · *The future of work with @Claude* (with Cat Wu, 11:26)
  - **URL:** https://www.youtube.com/watch?v=MhfnicQVkgY
  - **Summary:** Mostly product news. Worth it for goal-level delegation ("put up PR's for every bug in this channel") [0:07:09] and the case for working in public channels, so good practice spreads [0:06:08].

- **`2026-06-28`** · **X Post** · *Five archetypes: prototyper, builder, sweeper, grower, maintainer*
  - **URL:** https://x.com/bcherny/status/2071379474277613732
  - **Summary:** Proposes staffing by what people do instead of by job title, with a different mix depending on whether a product is before or after product-market fit. The sweeper, who simplifies, unships and optimizes, is a full role.

- **`2026-06-23`** · **X Thread** · *Claude Tag in Slack*
  - **URL:** https://x.com/bcherny/status/2069474681749754272
  - **Summary:** How he uses an agent as a teammate: tag it to write PRs, investigate incidents and answer ownership questions, with one isolated sandbox per thread that is thrown away afterwards.

- **`2026-06-19`** · **Talk** · *@Scale Fireside Chat* (41:05)
  - **URL:** https://www.youtube.com/watch?v=Z47vatpsGPI
  - **Summary:** The bottleneck chain from code to code review to security review, and what that does to human review: he now judges whether a PR should exist instead of hunting for bugs [0:27:01]. Also loops as "a higher order function" over agents [0:09:49], and a frank list of what models still do worse than people: product sense and distributed-systems design [0:35:44].

- **`2026-06-17`** · **X Post** · *Guardrails plus a verifier in a loop*
  - **URL:** https://x.com/bcherny/status/2067272742253232211
  - **Summary:** One-paragraph job description for engineers now: put the right guardrails in place, run the agent with a verifier in a loop, feed it tasks or the data to find its own, and keep removing bottlenecks.

- **`2026-06-11`** · **Write-up** · *The man who built Claude Code hasn't written code by hand in months* (Fortune)
  - **URL:** https://fortune.com/2026/06/11/anthropic-claude-boris-cherny-doesnt-write-code-by-hand-anymore/
  - **Summary:** Article on the Fortune Brainstorm Tech talk below. Useful for its plain summary of bottleneck migration: automating one stage moves the friction instead of removing it.

- **`2026-06-09`** · **X Post** · *Self-verification loops*
  - **URL:** https://x.com/bcherny/status/2064426115255730578
  - **Summary:** Says why verification matters more as models get stronger: it lets the model run longer and land closer to what you intended. Links a teammate's walkthrough of turning manual checks into a loop.

- **`2026-06-09`** · **X Post** · *Coding is the easy part* (reply to ThePrimeagen)
  - **URL:** https://x.com/bcherny/status/2064136590667256229
  - **Summary:** Lists what coding agents have not solved: debugging, operating services, scaling, deciding what to optimize, capacity, talking to users and planning.

- **`2026-06-08`** · **X Post** · *Five tips for running Opus autonomously for hours or days*
  - **URL:** https://x.com/bcherny/status/2063792263067754658
  - **Summary:** Auto mode, dynamic workflows, `/goal` or `/loop`, the cloud, and end-to-end self-verification with a real browser, simulator or running service.

- **`2026-06-08`** · **Interview** · *Reflecting on a year of Claude Code* (with Cat Wu, 18:07)
  - **URL:** https://www.youtube.com/watch?v=Hth_tLaC2j8 (His summary: https://x.com/bcherny/status/2064034799711588805)
  - **Summary:** Short and dense. When Claude makes a mistake, change the system so it does not recur [0:00:31]; verification means "can the agent run the thing" [0:01:02]; use the smallest possible prompt and tool set [0:16:22]. *Speakers are not labeled in the captions, so some lines may be Cat's.*

- **`2026-06-08`** · **Interview** · *Fortune Conversations: From Prompts to Power* (19:57)
  - **URL:** https://www.youtube.com/watch?v=KDOGK4Mbxq0
  - **Summary:** The most practical of the press interviews. Try his exercise for finding loops: keep a one-day diary of your work and highlight it, and "every color is is its own loop" [0:17:13]. Also explains review as spending tokens for quality [0:05:04] and why he no longer writes design docs or six-month roadmaps [0:12:39].

- **`2026-06-02`** · **Interview** · *Acquired Unplugged: Claude Code & the Future of Engineering* (WorkOS, 29:37)
  - **URL:** https://www.youtube.com/watch?v=RkQQ7WEor7w (Takeaways: https://workos.com/blog/boris-cherny-claude-code-acquired-interview-takeaways)
  - **Summary:** Source of "I don't prompt Claude anymore. I have loops that are running" [0:11:10]. The best moment is him dropping a long-held rule (no classes, only functions) after the model kept writing classes and the result was still good [0:27:26].

- **`2026-05-29`** · **X Thread** · *What steps can you delete?* (on Salesforce)
  - **URL:** https://x.com/bcherny/status/2060390852619272526
  - **Summary:** Says the biggest wins come from teams "completely changing how they work, not speeding up what they already do," and points out that quality rose with output because guardrails were built into the workflow.

- **`2026-05-28`** · **Hacker News** · *What I used dynamic workflows for*
  - **URL:** https://news.ycombinator.com/item?id=48312433
  - **Summary:** Six real jobs with numbers, including 69 simplification PRs that deleted more than 10,000 lines, a 61% faster SDK startup from repeated profiling, and replacing regex-based static analysis with a real parser.

- **`2026-05-27`** · **Hacker News** · *How to use `/code-review` by effort level*
  - **URL:** https://news.ycombinator.com/item?id=48296387
  - **Summary:** Treats review depth as a dial matched to risk, from a cheap low-effort pass to a slow, expensive one, with an option to apply the fixes.

- **`2026-05-26`** · **Interview** · *Casey Newton: Claude Code's creator on the end of the software engineer* (1:02:24)
  - **URL:** https://www.youtube.com/watch?v=PZ9u6DR8qOU (Edited transcript, `2026-05-27`: https://www.platformer.news/boris-cherny-interview-ai-jobs/)
  - **Summary:** Mainly about jobs, but it holds the full, scoped quote: "coding is solved for the kinds of coding that I do" [0:30:11], because he works on small, new codebases. Also "the only way to make it better is to listen to people" [1:00:34].

- **`2026-05-24`** · **X Post** · *My #1 tip is auto mode* (and dropping plan mode)
  - **URL:** https://x.com/bcherny/status/2058519809214607704 (Plan mode: https://x.com/bcherny/status/2058523623665627193)
  - **Summary:** The turning point in two short posts. Permission prompts are what stop you from running agents in parallel, and Opus 4.7 "no longer needs Plan Mode for most tasks."

- **`2026-05-20`** · **Podcast** · *Big Technology with Alex Kantrowitz* (57:24)
  - **URL:** https://www.youtube.com/watch?v=Z6IT4gjrcPE
  - **Summary:** Business-focused. Keep a personal set of tasks the model failed at and retry them on every release [0:12:14]; give people tokens and safety to experiment instead of usage mandates [0:16:20].

- **`2026-05-20`** · **Interview** · *Sky News: Will AI kill coding jobs?* (6:34)
  - **URL:** https://www.youtube.com/watch?v=KRJzonECIY4
  - **Summary:** Short, chart-led and about society. Included for completeness; there is little on how he builds software.

- **`2026-05-19`** · **Talk** · *Code with Claude London 2026: Opening Keynote* (Boris opens, to about 0:11:45)
  - **URL:** https://www.youtube.com/watch?v=6amLO7I9xdg
  - **Summary:** A personal opening about learning on a TI-83 calculator. His argument is that tooling stretched the distance between "I have an idea" and "it runs," and that agents are collapsing it again.

- **`2026-05-06`** · **Talk** · *Live coding session with Boris Cherny and Jarred Sumner* (32:00)
  - **URL:** https://www.youtube.com/watch?v=DlTCu_pNDHE
  - **Summary:** The best demonstration of a closed loop. Bun's bot reproduces each GitHub issue and may only open a PR with a test that fails on the old build and passes on the new one [0:02:45]. Boris's framing: give the model a metric and a way to verify, then let it iterate [0:21:06]. *Jarred drives most of the demo.*

- **`2026-05-06`** · **Interview** · *CNBC: Head of Claude Code on the future of work* (16:36)
  - **URL:** https://www.youtube.com/watch?v=kRgdkOw82F0
  - **Summary:** Light on practice. The two useful points are building for what users already try to do with your product [0:05:35] and rebuilding the process around a new tool instead of adding it beside the old process [0:07:07].

- **`2026-05-04`** · **Talk** · *Sequoia AI Ascent: Why Coding Is Solved, and What Comes Next* (24:36)
  - **URL:** https://www.youtube.com/watch?v=SlGRN8jh2RI
  - **Summary:** Explains choosing TypeScript and React because they were "on distribution" for a weaker model [0:05:35], and loops as "the simplest thing that works" for parallel work [0:07:36]. His design standard: "it's not on users to figure out how to hold the tools better" [0:20:15].

---

### Early 2026 (January – April 2026): Verification, Plan Mode & a Shared `CLAUDE.md`

- **`2026-04-23`** · **X Post** · *Post-mortem on Claude Code quality*
  - **URL:** https://x.com/bcherny/status/2047375800945783056 (What the team got wrong: https://news.ycombinator.com/item?id=47880132)
  - **Summary:** Accountability in public. On Hacker News he says lowering the default effort level "was not the right decision" even though it passed evals and dogfooding, because people stay on defaults and "we should have anticipated this."

- **`2026-04-16`** · **X Thread** · *Tips to get more out of Opus 4.7*
  - **URL:** https://x.com/bcherny/status/2044847848035156457
  - **Summary:** The move to autonomy: auto mode, effort levels, focus mode, and a `/go` skill that tests end to end, simplifies, then opens a PR. "For long running work, verification is important because that way when you come back to a task, you know the code works."

- **`2026-04-01`** · **X Post** · *It's never an individual's fault*
  - **URL:** https://x.com/bcherny/status/2039210700657307889 (Speed over process: https://x.com/bcherny/status/2039207155069505693)
  - **Summary:** After a source-code leak caused by a missed manual deploy step, he blames "the process, the culture, or the infra," and argues for the counter-intuitive fix: more automation so you can go faster, instead of more process.

- **`2026-03-30`** · **X Thread** · *Hidden and under-utilized features in Claude Code* (15 tips)
  - **URL:** https://x.com/bcherny/status/2038454336355999749
  - **Summary:** Look past the feature list for two ideas: hooks for logic that must run every time, and turning workflows into skills plus loops. Repeats the browser analogy: ask someone to build a website without a browser and the result will probably not look good.

- **`2026-03-11`** · **Talk** · *STATION F: "I have not written a single line of code since November"* (event date; article undated)
  - **URL:** https://stationf.co/news/boris-cherny
  - **Summary:** Written takeaways from a Paris founder talk on product overhang, bottom-up adoption by engineers, and learning from real use what a lab cannot show.

- **`2026-03-09`** · **X Post** · *Code Review, and why separate context windows find more bugs*
  - **URL:** https://x.com/bcherny/status/2031089411820228645 (Reasoning: https://x.com/bcherny/status/2031151689219321886)
  - **Summary:** Review became the bottleneck once output per engineer rose 200%. The second post gives the theory behind multi-agent review: the same model finds bugs it wrote when it looks with a fresh, uncorrelated context, much as a coworker does.

- **`2026-03-07`** · **X Post** · */loop*
  - **URL:** https://x.com/bcherny/status/2030193932404150413
  - **Summary:** Introduces recurring agent tasks, with babysitting PRs as the main example. The start of his shift from prompting agents to writing loops that prompt them.

- **`2026-03-04`** · **Podcast** · *The Pragmatic Engineer: Building Claude Code with Boris Cherny* (1:37:59)
  - **URL:** https://www.youtube.com/watch?v=julbw1JuAz0 (Article: https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)
  - **Summary:** The deepest engineering interview. Finish every migration, because half-migrated code confuses people and models alike [0:19:18]; turn a repeated review comment into a lint rule after three or four instances [0:41:13]; layer types, linters and builds under AI review [0:44:47]; safety is a "Swiss cheese model" [0:48:19]; and glob and grep beat a vector database [0:51:52]. At this date a person still approved every change [0:43:15].

- **`2026-02-28`** · **X Post** · */simplify and /batch*
  - **URL:** https://x.com/bcherny/status/2027534984534544489
  - **Summary:** Makes cleanup a standard step after coding and fans large, parallelizable migrations out to many isolated agents.

- **`2026-02-24`** · **Podcast** · *The Vergecast: How Claude Code Claude Codes* (Boris from 0:04:39 to 0:36:52)
  - **URL:** https://www.youtube.com/watch?v=IvDnGRFMmgE
  - **Summary:** Explains what changed with Opus 4.5: the model started testing its own code [0:08:18]. After each release he rechecks anything he still does by hand [0:17:28]. For high-stakes tasks, have the agent triple-check and then check it yourself [0:24:06].

- **`2026-02-21`** · **X Thread** · *Built-in git worktree support*
  - **URL:** https://x.com/bcherny/status/2025007393290272904
  - **Summary:** One isolated worktree per agent so parallel edits do not collide. *Since replaced in his own workflow by cloud sessions.*

- **`2026-02-19`** · **Podcast** · *Lenny's Podcast: What happens after coding is solved* (1:27:45)
  - **URL:** https://www.youtube.com/watch?v=We7BZVKbCVw
  - **Summary:** The best source on product and team principles. Under-fund projects a little so people automate [0:24:15]; spend tokens freely first and optimize once something works [0:25:47]; latent demand is "the single most important principle in product" [0:46:34]; give the model tools and a goal instead of a rigid workflow [1:03:54]; and build for the model six months out [1:05:56].

- **`2026-02-17`** · **Podcast** · *Y Combinator Lightcone: Inside Claude Code With Its Creator* (50:10)
  - **URL:** https://www.youtube.com/watch?v=PQU9o_5rHC4
  - **Summary:** Covers latent demand [0:29:00], "never bet against the model" [0:38:35], and code with a short shelf life: no part of Claude Code was around six months earlier [0:39:36]. In interviews he asks candidates for an example of when they were wrong [0:16:47].

- **`2026-02-14`** · **X Post** · *Great engineers are more important than ever*
  - **URL:** https://x.com/bcherny/status/2022762422302576970
  - **Summary:** One-line answer to why Anthropic still hires engineers: "Someone has to prompt the Claudes, talk to customers, coordinate with other teams, decide what to build next."

- **`2026-02-11`** · **X Thread** · *Ways to customize Claude Code*
  - **URL:** https://x.com/bcherny/status/2021699851499798911
  - **Summary:** Good defaults first, then deep customization through hooks, permissions, sandboxing and agents. The habit to keep: check settings into git so the whole team benefits.

- **`2026-02-11`** · **Hacker News** · *Is Claude Code being dumbed down?*
  - **URL:** https://news.ycombinator.com/item?id=46981968
  - **Summary:** A long, honest reply about designing a UI while the model changes underneath it ("product overhang"). Shows his feedback loop: dogfood, ship, admit the miss, iterate in public.

- **`2026-02-01`** · **X Post** · *Why Claude Code dropped RAG*
  - **URL:** https://x.com/bcherny/status/2017824286489383315
  - **Summary:** Early versions used RAG with a local vector database. Agentic search generally worked better and was simpler, without "the same issues around security, privacy, staleness, and reliability."

- **`2026-01-31`** · **X Thread** · *10 tips from the Claude Code team*
  - **URL:** https://x.com/bcherny/status/2017742741636321619
  - **Summary:** Widely shared, and partly out of date: worktrees, plan mode and detailed specs are practices he later dropped. Still current: make the agent prove its work ("Prove to me this works"), turn daily tasks into skills, and use it to learn, including a spaced-repetition skill that quizzes you.

- **`2026-01-29`** · **Write-up** · *Top engineers at Anthropic, OpenAI say AI now writes 100% of their code* (Fortune)
  - **URL:** https://fortune.com/2026/01/29/100-percent-of-code-at-anthropic-and-openai-is-now-ai-written-boris-cherny-roon/
  - **Summary:** News report built around his reply to Andrej Karpathy. Useful for context on what counted as surprising in January 2026.

- **`2026-01-27`** · **X Post** · *Reply to Karpathy on code quality and hiring*
  - **URL:** https://x.com/bcherny/status/2015979257038831967
  - **Summary:** Agrees that the model over-complicates, leaves dead code and avoids refactoring. Predicts no "slopcopolypse" because models will also get better at cleanup, and recommends review from a fresh context window on every PR in the meantime.

- **`2026-01-13`** · **X Thread** · *Latent demand, from inside Anthropic*
  - **URL:** https://x.com/bcherny/status/2010923222813065308
  - **Summary:** The story behind Cowork. A coworker, then a designer, finance, sales and a researcher each used a rough terminal prototype for work it was not built for, which showed him what to build next.

- **`2026-01-09`** · **GitHub Repo** · *`code-simplifier` agent*
  - **URL:** https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier (Announcement: https://x.com/bcherny/status/2009450715081789767)
  - **Summary:** The team's cleanup agent, released for anyone to use. Run it at the end of a long session or on a complex PR, so simplification is a separate step and not an afterthought.

- **`2026-01-03`** · **X Post** · *Whittle your CLAUDE.md down*
  - **URL:** https://x.com/bcherny/status/2007569961796153649
  - **Summary:** The first clear version of his deletion method: remove the file, add instructions back one at a time as you see mistakes, and repeat every few months.

- **`2026-01-02`** · **X Thread** · *How I use Claude Code* (13 tips; his most-liked post in this catalog)
  - **URL:** https://x.com/bcherny/status/2007179832300581177
  - **Summary:** The thread that made his workflow famous: a "surprisingly vanilla" setup, parallel sessions, plan mode, a shared `CLAUDE.md` that grows from mistakes, and verification as "probably the most important thing." Compare it with `2026-12-23` to see what changed in a year.

- **`2026-01-01`** · **X Post** · *When to update CLAUDE.md*
  - **URL:** https://x.com/bcherny/status/2006868113317671393
  - **Summary:** Two triggers: when Claude makes a mistake while you work, and when a teammate makes one in code review, so it is caught next time.

---

### 2025: Launch, Thin Wrappers & the Move Away from the IDE

- **`2025-12-27`** · **X Post** · *A year of Claude Code*
  - **URL:** https://x.com/bcherny/status/2004887829252317325 (Three tips the same day: https://x.com/bcherny/status/2004711722926616680)
  - **Summary:** Reports 259 PRs in thirty days, all written by Claude, and concludes that "code is no longer the bottleneck." His three tips that day: plan mode, a way to verify output, and "Hold the same bar for human and Claude code."

- **`2025-12-26`** · **X Post** · *Unlearning old assumptions* (reply to Karpathy)
  - **URL:** https://x.com/bcherny/status/2004626064187031831
  - **Summary:** He debugged a memory leak by hand while a coworker asked Claude to take and read a heap dump, and it solved the problem in one shot. Newer engineers can do better because they lack "legacy memories formed when using old models."

- **`2025-12-15`** · **Podcast** · *Ryan Peterman: What Grew His Career and Building at Anthropic* (1:24:32)
  - **URL:** https://www.youtube.com/watch?v=AmdLVWMdjOk (Scoping clip, `2026-01-09`: https://www.youtube.com/watch?v=mz4UDbi7oBw)
  - **Summary:** The best source on his engineering before AI. Type signatures matter more than the code [0:16:14]; rough out technical scope in about 30 minutes and give experts a straw man [0:34:40]; settle an architecture deadlock with a timed design competition [0:33:07]; unship features that miss a usage bar [0:54:01]; and keep coding, or you lose your intuition [0:46:21].

- **`2025-12-13`** · **Hacker News** · *How can I get better at using AI for programming?*
  - **URL:** https://news.ycombinator.com/item?id=46256606
  - **Summary:** Four tips: record repeated mistakes in `CLAUDE.md`, plan first, give the model a way to check its work, and use the best model. Two of the four are still his advice a year later.

- **`2025-10-29`** · **Podcast** · *Every (AI & I): The Secrets of Claude Code From the Engineers Who Built It* (with Cat Wu, 1:10:11)
  - **URL:** https://www.youtube.com/watch?v=IDSAMqip6ms (Episode page: https://every.to/podcast/how-to-use-claude-code-like-the-people-who-built-it)
  - **Summary:** Product craft. Solve your own problem first [0:13:18], build something hackable and watch how people abuse it [0:34:43], and turn each mistake into a durable rule or test [0:31:41]. *Speakers are not labeled in the captions; these three are attributed to Boris from context.*

- **`2025-09-23`** · **Write-up** · *How Claude Code is built* (Gergely Orosz, The Pragmatic Engineer)
  - **URL:** https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built
  - **Summary:** Reported from interviews with Boris, Sid Bidasaria and Cat Wu. Documents a stack chosen for what the model already knows, ten or more real prototypes per feature, and a subagents feature built in three days with two days of work thrown away.

- **`2025-09-02`** · **Interview** · *The future of agentic coding with Claude Code* (Anthropic, 20:20)
  - **URL:** https://www.youtube.com/watch?v=iF9iV4xponk
  - **Summary:** Says "the code itself is no longer precious" but still tells learners to master the craft: languages, compilers, system design [0:16:49]. Also explains his feedback habit (fix it fast, then reply) [0:09:40] and matching your approach to easy, medium and hard tasks [0:18:52].

- **`2025-07-04`** · **Talk** · *Claude Code & the evolution of agentic coding* (AI Engineer World's Fair, 18:12)
  - **URL:** https://www.youtube.com/watch?v=Lue8K2jqfKk (Talk page: https://ai.engineer/talks/Lue8K2jqfKk-claude-code-evolution-agentic-coding)
  - **Summary:** A short history of programming tools leading to a product that is "intentionally simple" because nobody knows the right interface yet [0:08:11]. Explains why test-driven development works better with agents: a target to iterate against [0:14:20].

- **`2025-06-04`** · **Interview** · *A conversation on Claude Code* (Anthropic, 20:44)
  - **URL:** https://www.youtube.com/watch?v=Yf_1w00qIKc
  - **Summary:** On dogfooding ("when you use a product that has obviously been dog fooded, you can feel it") [0:04:05], and on relearning what a model can do at every release [0:14:47]. At this date he still edited the last mile in an IDE.

- **`2025-05-22`** · **Talk** · *Mastering Claude Code in 30 minutes* (Code with Claude, 28:07)
  - **URL:** https://www.youtube.com/watch?v=6eBSHbLKuN0
  - **Summary:** The original tutorial, often re-uploaded with newer dates. Start by asking questions about a codebase before editing it [0:04:21], give the agent a way to see its result [0:11:01], and keep `CLAUDE.md` short [0:13:03]. The commands have aged; these three ideas have not.

- **`2025-05-07`** · **Podcast** · *Latent Space: Claude Code, Anthropic's Agent in Your Terminal* (with Cat Wu, 1:16:22)
  - **URL:** https://www.youtube.com/watch?v=zDmW5hJPsvQ (Labeled transcript: https://www.latent.space/p/claude-code)
  - **Summary:** The founding statement of his design philosophy: "when the model's so good, the simple thing usually works. You don't have to over-engineer it" [0:08:47]. Also a semantic linter written as one bullet of markdown in CI [0:21:57], cheap tests and lint rules raising the quality bar [0:37:12], and pre-commit checks limited to types in about five seconds [1:01:29].

- **`2025-04-18`** · **Blog/Site** · *Claude Code: Best practices for agentic coding* (Anthropic Engineering)
  - **URL:** https://www.anthropic.com/engineering/claude-code-best-practices (now redirects to https://code.claude.com/docs/en/best-practices)
  - **Summary:** The original guide, credited in its acknowledgements as "Written by Boris Cherny": explore and plan before coding, write tests first, iterate against a visual target, and tune your `CLAUDE.md`. The live page is a later rewrite by the docs team.

- **`2025-02-24`** · **Hacker News** · *Launch-day thread for Claude Code*
  - **URL:** https://news.ycombinator.com/item?id=43163488 (Agentic search over RAG: https://news.ycombinator.com/item?id=43164253)
  - **Summary:** Day-one answers that already contain his lasting ideas: fit into the tools people have, expose the raw model, and prefer agentic search because it won in testing.

---

### 2017 – 2024: Pre-AI Foundations (Types, Simplicity & Leverage)

*Selected sources that explain the habits he later applied to agents.*

- **`2024-06-19`** · **Blog/Site** · *NPM and NodeJS should do more to make ES Modules easy to use*
  - **URL:** https://borischerny.com/javascript,/typescript/2024/06/19/ES-Modules-Are-A-Mess.html
  - **Summary:** Measures adoption with real data from GitHub and NPM before arguing for a fix. A clean example of the data-first method he describes in *I am often wrong*.

- **`2023-12-10`** · **Blog/Site** · *Learning to work (very) remotely*
  - **URL:** https://borischerny.com/tech/2023/12/10/Working-Remotely.html
  - **Summary:** How a time zone with no meetings turned a tech lead back into a full-time coder at Instagram. Shows his approach to leverage: fix the abstractions that slow everyone down, delegate projects early, and lead "from behind."

- **`2019-12-24`** · **Blog/Site** · *React+TypeScript: Use unions of objects for props*
  - **URL:** https://borischerny.com/typescript/react/2019/12/24/Use-unions-of-objects.html
  - **Summary:** Replace a bag of optional props with a union, so invalid combinations do not compile. The same idea as "make illegal states unrepresentable" in Lauren Tan's `2026-10-26` post.

- **`2019-10-16`** · **Podcast** · *Software Engineering Radio 384: Boris Cherny on TypeScript* (50:12)
  - **URL:** https://se-radio.net/2019/10/episode-384-boris-cherny-on-typescript/
  - **Summary:** Presents gradual typing as compile-time verification you can add to a codebase bit by bit, catching common mistakes without too much burden on the programmer.

- **`2019-09-08`** · **Blog/Site** · *On Contagion*
  - **URL:** https://borischerny.com/philosophy/of/programming/2019/09/08/On-Contagion.html
  - **Summary:** Some properties, such as async, exceptions and state, spread to every caller. He argues they belong in the types, because consumers need to know about them.

- **`2019-05`** *(approximate)* · **Book** · *Programming TypeScript: Making Your JavaScript Applications Scale* (O'Reilly)
  - **URL:** https://www.oreilly.com/library/view/programming-typescript/9781492037644/ (His notes on writing it, `2019-05-26`: https://borischerny.com/writing/2019/05/26/Tips-For-Writing-A-Technical-Book.html)
  - **Summary:** The long form of his habit of thinking in types before code. The companion post applies product habits to writing: outline first, and get feedback early and often.

- **`2018-11-16`** · **Talk** · *Introducing Undux: Simple Typesafe State Management for React* (React Boston, 21:25)
  - **URL:** https://www.youtube.com/watch?v=CpOE-JrtAdc (Repo: https://github.com/bcherny/undux)
  - **Summary:** His simpler, type-safe alternative to Redux. An early case of doing the simple thing and of solving his own problem first.

- **`2017-07-14`** · **Blog/Site** · *Options in TypeScript* & *Angular 1: 8 Lessons For Designing JavaScript Frameworks*
  - **URL:** https://borischerny.com/typescript/javascript/%22functional/programming%22/scala/haskell/2017/07/14/Options-in-TypeScript.html · https://borischerny.com/javascript/2017/07/14/The-8-Worst-Things-About-Angular-1.html
  - **Summary:** The first moves null checks into the type system. The second criticizes hidden watchers and feedback loops that make behavior impossible to predict, an early argument for explicit, traceable systems.

---

## Community Archives

Useful for finding posts. Check anything important against the original, because both are unofficial.

- **`howborisusesclaudecode.com`** — https://howborisusesclaudecode.com/ — 154+ tips by Boris and teammates, grouped by thread. States that it is not affiliated with Anthropic.
- **`SKZL-AI/boris-cherny-claude-code-playbook`** — https://github.com/SKZL-AI/boris-cherny-claude-code-playbook — Tips tagged by theme and date, updated by automation since `2026-05-12`. Its own changelog says it often cannot reach the original posts, and it had not picked up the `2026-12-23` thread when this catalog was written.

---

## Verification Notes

- **X posts:** read in full through a public mirror of the X API (`2026-12-23`). Dates come from the post IDs, which encode the exact time. More than 600 of his posts were reviewed; product announcements, support replies and jokes were left out.
- **Videos and podcasts:** titles, dates and durations come from YouTube metadata. Summaries come from the full captions, or the labeled transcript for Lex Fridman and Latent Space. Quotes were matched to the transcript text by script. Auto-captions write "Claude" as "quad" or "cloud," so quotes containing the name were avoided or corrected.
- **Hacker News:** text and dates come from the Hacker News search API. All 711 items under his account were listed, and the 131 comments since February 2025 were reviewed.
- **Not included:** many YouTube uploads with 2026 dates are copies of the May 2025 *Mastering Claude Code* talk, the Lenny episode or the YC episode. They are not separate sources.
- **Found but not summarized**, because no captions were available: the Japanese interview by [NewsPicks](https://www.youtube.com/watch?v=Wi5cXICGCB0) (`2026-06-06`) and the [San Francisco keynote](https://www.youtube.com/watch?v=GMIWm5y90xA) of Code with Claude (`2026-05-06`).
- **Limits:** X has no public search here, so posts that nobody has cited elsewhere may be missing. Productivity numbers are self-reported by Boris or Anthropic, use different baselines, and come from the company that sells the product.
