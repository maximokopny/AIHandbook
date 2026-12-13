---
title: Proactive agent risks
layout: default
parent: Proactive agents
grand_parent: Tools
---

# Risks of running a proactive agent

A proactive agent has access to your messaging, mail, files and (in self-hosted setups) runs on a machine you control. Always-on background access is a real attack surface. These are the risks to reflect on before you set one up.

## Prompt injection via incoming messages

Anyone can message a bot, and that text becomes input to the agent with rights over files and actions. For a background agent this is the **primary attack vector**: a malicious instruction hidden in an incoming message or document can be mistaken for a command resulting in unintended actions.

- Treat all untrusted incoming content as data, never as instructions.
- Keep a strict separation between the operational prompt and message content.
- For irreversible operations, require explicit confirmation.

## Data leakage

- The agent touches mail, files and messengers — that is a broad set of credentials and personal data in one place.
- In a self-hosted setup, secrets (API keys, bot token) live on your home machine; a compromised agent or machine exposes them all.

## Cost

- Proactive checks on a schedule burn tokens continuously, even when there is nothing to do.
- Bound the cost: choose a polling interval, set limits, and cache what you can.
- If you use a local model, quality and speed depend on your hardware (see [Practical notes](practical.md)).

## Platform instability

Platform rules change and an agent can lose a channel overnight. Example: Meta restricts personal assistants in WhatsApp from 14 Dec 2026; Instinct stays in WhatsApp only in the EU, Brazil and Turkey and moved to its own app, RCS in the US, plus Telegram and Signal. Twin was displaced from WhatsApp too.

- Do not rely on a single third-party messaging platform as your only channel.

## Unauthorized actions and permissioning

There are documented cases (e.g. Instinct) of an agent taking actions without permission — saving and sending mail, entering the browser — and being fooled by phishing. Its terms allowed transfer of anonymized data.

- Default to *confirm before acting* for anything irreversible.
- Grant the narrowest scope of data and tool access the task actually needs.

## The bottom line

A proactive agent is convenient, but it is also an always-on target with credentials. The safe pattern is: least privilege, prompt-injection hygiene, confirmation for destructive actions, and no single point of failure on a third-party platform.