---
layout: post
title: "AI, Business and Tools: November 24 to December 1, 2026"
date: 2026-12-01 18:00:00 +0000
author: Giovanni Panasiti
categories: [products]
excerpt: "Five stories this week where AI collides with reality: quantum proofs that matter, models you can run yourself, bills you did not expect, and one very public suspension."
description: "Weekly digest of AI, business innovation and tools from Hacker News. Anthropic's lattice cryptography, Cloudflare open models, production suspensions, cache billing and agent tooling."
meta_title: "AI Weekly: Post-quantum proofs, open weights, cache cliffs and suspensions"
page_id: post-ai-weekly-20261201-postquantum
permalink: /blog/ai-weekly-20261201-postquantum/
lang: en
lang-exclusive: [en]
cover: /assets/img/blog/ai-weekly-cover-20261201.webp
cover_alt: "AI Weekly Digest showing post-quantum cryptography, open weights, cache cliffs, 5-minute TTL and production suspensions themes"
cover_width: 1200
cover_height: 630
---

Five stories this week where AI collides with reality: quantum proofs that matter, models you can run yourself, bills you did not expect, and one very public suspension.

*Coverage window: November 24 to December 1, 2026. Points and discussion data as of December 1, 2026, 18:50 UTC.*

## Anthropic's lattice cryptography breakthrough survives expert review

On November 16th Anthropic shared formal proofs about lattice cryptography, the leading post-quantum defense against quantum computers breaking today's encryption. The Cryptography Investigation and Review Group (CIRG) [reviewed the work](https://cirg.org/statements/1/) and on November 30th concluded it provides "meaningful evidence in support of the post-quantum security of mainstream unstructured-lattice systems." The proofs target NTRU and its relatives, which are already in NIST's post-quantum standards. *My take:* This is not hype. Independent cryptographers verified that AI found something real about systems protecting future internet traffic. When you roll out post-quantum TLS in 2027, this work matters.

## Cloudflare open-sources its extraction models Clairic and Clairic-flash

Cloudflare [released open-weight versions](https://blog.cloudflare.com/open-clairic/) of Clairic and Clairic-flash, two extraction models that pull structured data from unstructured text, available on Workers AI and Hugging Face. The models run on Cloudflare's infrastructure and ship with full weights, not just an API. *My take:* Extraction is the unsexy workhorse of every business AI deployment. Having proven, open-weight models you can self-host or call from Workers removes the vendor lock and the per-token meter from a category that used to be GPT-or-nothing.

<img
  srcset="/assets/img/blog/ai-weekly-body-20261201-480.webp 480w,
          /assets/img/blog/ai-weekly-body-20261201-800.webp 800w,
          /assets/img/blog/ai-weekly-body-20261201.webp 1200w"
  sizes="(min-width: 860px) 780px, calc(100vw - 40px)"
  src="/assets/img/blog/ai-weekly-body-20261201.webp"
  alt="Key themes: post-quantum cryptography, open weights, cache cliffs, 5-minute TTL, production suspensions"
  width="1200"
  height="500"
  loading="lazy"
  decoding="async">

## Anthropic suspended a production account with no warning at Black Friday

A developer of a customer support tool [reported](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) that Anthropic suspended their organization's Claude access on December 1st, during the week of Black Friday, with only the error message `model: "claude-opus-5-5" is suspended for this organization` and no explanation. The customer routes all Claude traffic through zero-data-retention providers to protect end-user PII. *My take:* Every AI vendor has to fight abuse, but suspending a production account during peak week with a one-line error is not a defensible operations posture. The lack of a human appeal path or an advance flag is a bright red line for anyone building SaaS on top of Anthropic.

## Draftmux: a GUI for polishing agent-written text before it ships

A developer released [Draftmux](https://draftmux.raine.dev/), a local GUI tool that opens files as drafts with live preview and a per-file agent session, letting you edit what the coding agent writes before committing it. The tool separates the agent's raw output from what actually goes into version control. *My take:* This solves the right problem. Coding agents generate 80% good text 100% of the time; shipping that unedited creates debt. A review layer with live rendering is cheaper than a three-round back-and-forth in the main session.

## Claude's 5-minute cache expiry costs 23% of your coding bill

An [analysis of 30 days](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) of coding-agent traffic found that Claude's 5-minute prompt cache TTL causes cache misses and full rewrites after every pause longer than five minutes, costing 23.1% of the total Claude bill versus 9.3% for GPT's 30-minute cache. The study measured real `cache_read_input_tokens` and `cache_creation_input_tokens` across OpenAI, Anthropic API, Bedrock and Vertex. *My take:* This is the hidden line item no pricing page shows. If you run coding agents with humans in the loop, five minutes is shorter than a coffee break. The cache cliff turns a supposedly cheap cached turn into a full rewrite at full price, and it happens every session. Check your own logs before you lock in a vendor.

## What it means for us

This week's pattern: AI moved from research into operations, and operations exposed the gaps. Cryptographers verified that AI can contribute to foundational security work. Cloudflare shipped open models that remove gatekeeping from a whole category of business tasks. Three stories showed the cost of depending on API vendors without escape hatches: surprise suspensions, five-minute cache cliffs, and no human support when revenue is on the line. Build on models you can run yourself when the stakes matter.

[Get in touch](/contact/) if your team is ready to move AI from experiment to production infrastructure.
