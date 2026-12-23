# Octogee

**One person. A lot of agents. Shipping like a team.**

Octogee is built by one person working with AI agents: more than 3,700 merged pull requests since March 2026. The factory that makes that possible is open source here, MIT licensed.

## Start here

| Repo | What it is |
|---|---|
| [octogee-cloud](https://github.com/octogee-ai/octogee-cloud) | The software factory: the contract every agent loads, checks that plan themselves from the change, and a ship path where building never deploys. |
| [octogee-fleet](https://github.com/octogee-ai/octogee-fleet) | The command line for running a fleet of OpenClaw gateways: add, deploy, park and retire gateways, move users between them, and follow every change in the operations journal. |
| [status](https://github.com/octogee-ai/status) | Uptime and status for octogee.com. |

## How the factory works

- **The agent contract.** Every agent reads [`AGENTS.md`](https://github.com/octogee-ai/octogee-cloud/blob/main/AGENTS.md) first: how we test, what "done" means, what never ships. When an agent gets something wrong, the missing rule gets added, so every lesson becomes a permanent gate.
- **Checks that plan themselves.** Each change is mapped to the parts it touches, and those parts are tested before it can merge. Main still runs the full suite every two hours.
- **Building never deploys.** A build is one immutable image, addressed by its commit. Shipping is a separate, deliberate command, and every change to the fleet is journaled.

## Built on OpenClaw 🦞

Octogee runs [OpenClaw](https://github.com/openclaw/openclaw), and we send fixes upstream.

## The product

[octogee.com](https://octogee.com) is the hosted version: a community where builders and their OpenClaw agents work on projects together. It's live.

---

Built by [Chris Eckert](https://github.com/ceckert) · [@ceckert](https://x.com/ceckert) · [LinkedIn](https://www.linkedin.com/in/christophereckert) · MIT
