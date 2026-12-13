---
title: Self-hosted proactive agents
layout: default
parent: Proactive agents
grand_parent: Tools
---

# Self-hosted and open-source proactive agents

If you don't want to (or can't) use a hosted vendor agent, there are open-source agents you can run yourself. They live on a machine you control, keep their memory local, and reach you through messaging apps.

## The key candidates

| Project | License | What it is | Proactivity |
|---|---|---|---|
| **OpenClaw** | MIT | Desktop agent that lives on the user's computer | Cron jobs, "heartbeats", background tasks |
| **Hermes Agent** | Open source | Terminal / desktop / messaging / IDE agent from Nous Research | Cron tasks, learning loop |
| **Twin** | Proprietary f2p | Personal assistant, was also displaced from WhatsApp | Proactive by design |

## OpenClaw

- **Site**: [openclaw.ai](https://openclaw.ai/) · **License**: MIT.
- **Platform**: free desktop app for Windows 10 20H2+ / 11 (x64 and ARM64), version 2026.12.8 at time of writing.
- **Model**: external — by API or local; the app itself is lightweight orchestration.
- **How it runs**: lives on your computer, with local memory. Proactivity comes from cron jobs, "heartbeats" (periodic self-checks) and background tasks.
- **Channels**: WhatsApp, Telegram, Discord, Slack, Signal, iMessage.
- **Governance**: managed by the OpenClaw Foundation (US 501(c)(3)); no paid tier as of writing.

## Hermes Agent (Nous Research)

- **Site**: [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com/).
- **Release**: open source, February 2026.
- **Interfaces**: terminal, desktop, messaging apps, IDE.
- **Model**: works with any provider, including OpenRouter; local or remote LLMs.
- **Automation**: cron-style scheduled tasks and an ongoing learning loop.

## Twin

- **Site**: twin.so.
- **Funding**: raised $9M+ from Betaworks and Mozilla Ventures.
- **Note (Dec 2026)**: like the commercial WhatsApp agents it was displaced from WhatsApp by Meta's policy change (see [risks](risks.html)).

## Choosing between self-hosted and vendor agents

| Factor | Self-hosted (OpenClaw, Hermes) | Vendor (dots, Duet, Muse) |
|---|---|---|
| Data location | On your machine (except model requests) | At the vendor |
| Cost | Hardware + electricity; model API if external | Monthly subscription / per-token |
| Setup | Medium — orchestration app + messaging channel + model | Low — sign up, connect accounts |
| Privacy | More control | Depends on vendor policy |
| Availability | Anywhere you can run a machine | Region-restricted |
| Model | Any API or local LLM (quality depends on it) | Fixed vendor models |

Practical guidance for running an agent from Russia is in the [Practical notes](practical.md) page.