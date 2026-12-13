---
title: Practical notes
layout: default
parent: Proactive agents
grand_parent: Tools
---

# Practical notes: running a proactive agent

This page collects the practical considerations from the transfer document: what a proactive agent really needs, and what to decide before you set one up.

## The hardware conclusion

For a proactive agent the hardware matters almost **only if you run the model locally**.

- The agent itself is lightweight orchestration: polling a messenger, cron, files. That runs on any CPU.
- A **local model** is the real bottleneck. On an old Intel Xeon E5 v3 (Haswell-E), 32 GB DDR4, HDD, with an NVIDIA GT 610 (1 GB, no CUDA 12), LM Studio + Qwen2.5-Coder-7B gave 4.6–5.3 tok/s on CPU. That pace makes a fully local always-on agent impractical.
- A fully local setup realistically needs an SSD and a usable GPU (e.g. a used RTX 3060 12 GB gives roughly 30–40 tok/s).
- Therefore the sane default for an always-on agent is: **external model API, agent orchestration on your CPU**. Speed only matters for the local-model path.

## What to decide before you set one up

1. **Agent tasks** — what it does on its own, without being asked: morning brief, mail triage, folder monitoring, reminders, calendar.
2. **Channel** — Telegram / mail / files / web chat. Choose one you can actually keep stable.
3. **Model and payment** — which model provider is actually available and payable from your region. Options worth checking separately (availability and terms vary — do not rely on memory): GigaChat API, YandexGPT, OpenRouter `:free`, DeepSeek, Qwen. Each needs individual verification of availability and billing.
4. **Hosting** — home PC (simpler, but only when it is switched on) or a cheap VPS.
5. **Token budget** — an always-on agent on a paid API is a continuous spend. Decide the polling interval, limits and caching up front.

## Choosing a channel

- Telegram works from Russia and is a natural channel for a self-hosted agent. It is a third-party platform whose rules can change, so keep a fallback.
- For self-hosted agents (OpenClaw, Hermes) Telegram is supported out of the box.

## Cost control

- Prefer a polling interval long enough to match your real needs — most tasks do not need per-second checks.
- Cache and batch: group work into daily summary tasks instead of many live queries.
- Set hard limits on tokens or spend if the provider supports them.

## Where notes went

The details behind this section (transfer context, file inventory, Instinct background, the WhatsApp policy change) are in the project's transfer document `proactive-agents-dialog-summary.md` in the repository root. That file is a personal working document and is not published to the site.