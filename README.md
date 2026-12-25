<h1 align="center">Zyvor Relay</h1>
<p align="center"><b>Never lose an accepted event.</b><br>
Durable events. Acknowledged notifications. Idempotent actions. Verified outcomes.</p>

<p align="center">
  <a href="https://zyvorai.github.io/relay-site/"><b>Explore the live demo ›</b></a> &nbsp;·&nbsp;
  <a href="https://zyvorai.github.io/relay-site/changelog.html">What’s new ›</a>
</p>

<p align="center">
  <img src="docs/assets/hero.svg" width="100%" alt="Zyvor Relay: Never lose an accepted event.">
</p>

Relay is for teams that cannot afford to drop an alert or repeat an action: it accepts events, delivers notifications until someone acknowledges them, runs actions and checks the outcome.

**Try it:** the [live demo](https://zyvorai.github.io/relay-site/) is a simulation that runs entirely in your browser with made-up data. The Relay core is private; ask [sales@zyvor.dev](mailto:sales@zyvor.dev) for access.

## Four guarantees

| | Guarantee | What it means |
|---|---|---|
| 01 | **Durable** | Accepted events are persisted before acknowledgement and survive restarts. |
| 02 | **Acknowledged** | Notifications retry with backoff until confirmed. |
| 03 | **Idempotent** | Critical actions execute once, even when the network repeats itself. |
| 04 | **Verified** | Outcomes are checked against reality, not assumed from a 200 OK. |

## How it works

```mermaid
flowchart LR
  E[Event] --> P[("Persisted<br/>PostgreSQL")] --> K[Accepted]
  K --> N["Notify, retry with backoff<br/>until acknowledged"]
  K --> A["Run action once"]
  A --> V["Check the outcome"]
```

## At a glance

- Single Go binary with an embedded operator console
- PostgreSQL storage, native TLS, OIDC with PKCE, multi-tenant
- Runs on a bare VM, k3s or Helm

## Open components

Public pieces around the private core: [relay-pubsub](https://github.com/zyvorai/relay-pubsub), [relay-edge](https://github.com/zyvorai/relay-edge) (site and device simulators) and [relay-edge-bridge](https://github.com/zyvorai/relay-edge-bridge).

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

This repository contains the built website only. A 30-day trial key is available from sales@zyvor.dev.
