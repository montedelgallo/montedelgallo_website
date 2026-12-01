---
layout: post
title: "Five Repos Bringing AI Agents to Real Software"
date: 2026-12-01 17:00:00 +0000
lang: en
lang-exclusive: [en]
categories: [products]
excerpt: "This week: T3 Code, Orca, CLI-Anything, rust-anything and PaperOrchestra. From phone-controlled Claude to incremental Rust rewrites."
description: "Five best GitHub repositories of the week: T3 Code for remote agent control, Orca for bot orchestration, CLI-Anything for agent-native software, rust-anything for checked Rust ports, and PaperOrchestra for research paper generation."
meta_title: "Five Repos Bringing AI Agents to Real Software — GitHub Weekly"
author: Giovanni Panasiti
page_id: post-github-weekly-20261201-fleet
permalink: /blog/github-weekly-20261201-fleet/
cover: /assets/img/blog/github-weekly-body-20261201.webp
cover_width: 1200
cover_height: 500
cover_alt: "Five GitHub repository cards showing T3 Code 86k stars, Orca 147k stars, CLI-Anything 68k stars, rust-anything 11.6k stars, and PaperOrchestra 6.3k stars"
---

Five repositories from this week, stars and releases as of December 1, 2026. One theme runs through all of them: agents that actually reach real software instead of stopping at toy demos.

**[T3 Code](https://github.com/pingdotgg/t3code)** by the Ping team brings remote control to Claude Code, Codex, Cursor and a dozen other agents. Start a thread at your desk, then approve the next command from your phone. 86,000 stars, MIT license, TypeScript. Created February 2026. It works by running the agents locally but exposing a fast interface across desktop, web and mobile apps. Every agent on your machine shows up in one place. The phone side lets you see diffs and approve commands live. Git is built in: each thread can get its own worktree, and you commit or PR with one button. It does not resell tokens—your own subscriptions power everything. [T3 Connect](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md) handles remote access over local network, Tailscale, or their own relay, and the README says performance is a feature measured like a bug. Open source matters here. If the project changes direction, you already have the full code to fork it.

**[Orca](https://github.com/stablyai/orca)** from Stably takes the same agents and puts them in parallel. You give one agent the big task and it starts workers in separate workspaces, coordinates them and hands the results back. 147,000 stars, also MIT, also TypeScript. March 2026. The desktop and mobile apps both run, and so do bots you deploy in Slack, Linear or GitHub: they answer with a pull request and you review in the same Orca interface. Native chat and raw CLI both work, and you can switch between them mid-conversation without losing context. [Automations](https://orca.dev/docs/cli/automations) let you schedule prompts—nightly dependency bump, weekly triage, flaky test sweeps. The [usage tracking](https://orca.dev/docs/agents/usage-tracking) page shows how much of your agent limits you have used and when they reset. Like T3, Orca brings your own everything: your Claude or Codex, your local or remote machines, your tools. When a server needs to stay up after the call returns, the background flag keeps it running and health-checks come in a separate call. [Computer use](https://orca.dev/docs/cli/computer-use) is in there for apps that have no CLI or API. Plugins from the community install in a click. The changelog updates daily, and they say the feature list in the README already lags behind what ships.

<img
  src="/assets/img/blog/github-weekly-body-20261201.webp"
  srcset="/assets/img/blog/github-weekly-body-20261201-480w.webp 480w,
          /assets/img/blog/github-weekly-body-20261201-800w.webp 800w,
          /assets/img/blog/github-weekly-body-20261201.webp 1200w"
  sizes="(min-width: 860px) 780px, calc(100vw - 40px)"
  alt="Five GitHub repository cards showing T3 Code 86k stars, Orca 147k stars, CLI-Anything 68k stars, rust-anything 11.6k stars, and PaperOrchestra 6.3k stars"
  width="1200"
  height="500"
  loading="lazy"
  decoding="async"
/>

**[CLI-Anything](https://github.com/HKUDS/CLI-Anything)** by Hong Kong University's Data Science lab makes any software agent-native. Feed it GIMP, Blender, Shotcut, LibreOffice or your own codebase, and the generator produces a full CLI the agent can drive. 68,000 stars, Apache 2.0, Python. March 2026. No pixel-clicking, no screenshots, no brittle RPA. The CLI wraps the real backend: GIMP gets Pillow plus GEGL, Blender gets bpy, Shotcut gets MLT, and everything outputs JSON for the agent plus human-readable formats for debugging. The plugin lives in Claude Code, Cursor, Pi, OpenCode, Codex, Hermes and more—install it once, then one slash command generates the whole CLI. The repo includes full working harnesses for [eighteen major applications](https://github.com/HKUDS/CLI-Anything#-demonstrations), each with a hundred or two hundred passing tests. The `[CLI-Hub](https://clianything.cc/)` is the registry: browse and install community CLIs, or add your own with a PR. For agents that query databases, the generator can turn scattered web APIs into one stateful CLI instead of dozens of raw calls. This is not about replacing GUI agents—it is about giving them a better tool. Once a CLI exists, you can synthesize tasks, evaluators and benchmarks entirely in code, iteratively refine them, and run them headless. The HARNESS.md document holds the lessons: use the real software, watch for the rendering gap where GUI effects apply at render time, map filters carefully between formats, handle non-integer frame rates with integer arithmetic, and set ±1 frame tolerance in tests.

**[rust-anything](https://github.com/erkamyaman/rust-anything)** by Erkam Yaman ports an app to Rust piece by piece, checking each step against recorded behaviour. 11,600 stars, Apache 2.0, Rust. Created November 16, 2026. It works on CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby, Java, PHP, C#, Kotlin and PowerShell. The `record` command runs the original on generated cases and your test suite, saving what each call returns, throws or prints. The `bridge` command generates the Rust crate and a wrapper so callers keep the original API. You or your agent write the Rust in `src/port.rs`. Then `diff` replays every recorded case against the Rust port and refuses to ship until they all match and `gate` passes. When replay passes with no fallback left and every unit passes gate, `app lift` leaves a pure Rust app. The original code is never touched. The `rust-anything go -- <workload>` command profiles the live app, bridges the hottest function, records it, hands the port to your agent, gates it, and switches it on—all automated. The setup integrates into Claude Code, Codex, Cursor, Gemini CLI and OpenCode, and any other MCP client can run `rust-anything mcp`. The `selftest` command plants wrong ports in a scratch folder and verifies that `diff` and `gate` catch each. A `rules` file keeps behaviour you corrected so later ports respect it. The crates and generated code in your repo are yours. Ports cannot prove every edge case, so testing and review still matter, but the process bounds the risk and keeps migrations checkable at every step instead of hoping it works at the end.

**[PaperOrchestra](https://github.com/google-research/paper-orchestra)** from Google Research uses multiple agents to turn pre-writing materials into submission-ready LaTeX manuscripts. 6,300 stars, Apache 2.0, Python. Created May 1, 2026. You give it ideas and experimental logs—unconstrained, no fixed format—and it produces outline, literature review, section writing, content refinement, plots and diagrams. The multi-agent pipeline orchestrates specialists for each part. Comprehensive literature synthesis searches, prioritizes and integrates relevant papers. Visual generation creates plots and supports conceptual diagrams. The [paper](https://yiwen-song.github.io/paper_orchestra/) by Yiwen Song, Yale Song, Tomas Pfister and Jinsung Yoon is online, and the arXiv preprint is 2604.05018. The dataset is not included in the code repository—the README says it will release separately later. Once it arrives, you download it, place it under `datasets/`, and run `paper_writing_cli.py` with paths to raw materials, LaTeX template and output folder. The code runs with or without plotting. This is a research artifact showing a method, not a commercial tool. It does not invent data or results. It assembles what you already gathered into a structured manuscript that still needs your review, but it closes the gap between raw research materials and something ready to submit.

## What It Means for Us

Agents have stalled at demos for months because connecting them to real software meant choosing between fragile automation, limited APIs, or rebuilding everything from scratch. These five repos all pick a different angle on the same bottleneck: get the agent past the interface and into the actual tool. T3 and Orca both handle the orchestration—remote control, parallel workers, cross-device coordination—so the agent operates at scale instead of in one locked terminal. CLI-Anything generates the structured command layer professional software never had, turning Blender and GIMP into something the agent can legitimately drive. rust-anything and PaperOrchestra both automate work that traditionally demanded human attention at every line—porting code with behavioural checks, or drafting papers with cited synthesis—and they bound the risk by making the output verifiable. This is not about replacing developers or researchers. It is about moving the agent past the toy phase and into the part of the workflow that actually ships. If your team runs agents for real work, these are the repos to watch. The code is out, the licenses are permissive, and the tooling finally fits the scale.

---

**Sources:**

- [pingdotgg/t3code on GitHub](https://github.com/pingdotgg/t3code)
- [stablyai/orca on GitHub](https://github.com/stablyai/orca)
- [HKUDS/CLI-Anything on GitHub](https://github.com/HKUDS/CLI-Anything)
- [erkamyaman/rust-anything on GitHub](https://github.com/erkamyaman/rust-anything)
- [google-research/paper-orchestra on GitHub](https://github.com/google-research/paper-orchestra)
- [r/BestGitHubRepos discoveries via bestgithubrepositories.com trending](https://bestgithubrepositories.com/trending/today)
- Star counts and release data as of December 1, 2026

Questions? [Contact us](/contact/).
