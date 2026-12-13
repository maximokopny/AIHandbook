---
title: Proactive agents
layout: default
parent: Tools
nav_order: 7
has_children: true
---

# Proactive (always-on) AI agents

A **proactive (always-on) agent** runs in the background 24/7 and initiates actions by itself — on a schedule, trigger or event — rather than only answering when asked. The 2026 wave brought hosted examples from OpenAI (dots), Anthropic (Claude Duet), Meta (Muse), xAI (Grok Bot) and Google (Gemini), plus open-source agents you can run yourself (OpenClaw, Hermes Agent).

This section is organised into four parts:

- **[Proactive agents from vendors](vendors.html)** — the hosted products and what each offers.
- **[Self-hosted proactive agents](self-hosted.html)** — open-source agents you run on your own machine.
- **[Practical notes](practical.html)** — hardware needs, what to decide before you build one, and cost control.
- **[Risks](risks.html)** — prompt injection, data leakage, platform instability and permissioning.

A common decision when evaluating any of these is **self-host vs provider** — the same trade-off as elsewhere in this handbook, but for an always-on agent it has added weight because data accesses messengers, mail and files continuously.

## How proactivity works

- **Heartbeat** — a periodic "self-check": the agent wakes, looks for anything to do, reports if needed.
- **Scheduled tasks / cron** — actions fired on a timer.
- **Triggers** — events such as a new message, file change or mail arriving.
- **Zero-UI** — interaction through a messenger or voice rather than an app with buttons.

See the vendor and self-hosted pages for concrete examples of each pattern.