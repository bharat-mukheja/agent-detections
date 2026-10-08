# agent-detections

SIEM-layer correlation rules for agent runtime. The companion to `agent-policy-pack` — that repo answers what an agent can reach, this one answers how you'd know.

<!-- BLOCKED until BHA-155 (15 Sep) and BHA-20. The thesis paragraph goes here.
     Verify in the schema package, not the site copy: which document governs, AOS
     or ACS v0.1.1 (a fork of the AOS repo), and whether agent fields still land
     under `unmapped.aos`. If they do, the claim is that no portable Sigma rule
     can compile against them and OCSF has a documented event_class workflow to
     fix it. If ACS already fixed it, this repo needs a different reason to exist.
     BHA-20 also produces the minimum field set to name as the specific ask. -->

## Not a replacement for ATR

Agent Threat Rules already holds the agent-layer rule slot — MIT, ~768 rules, shipped in Microsoft's Agent Governance Toolkit, Cisco AI Defense and MISP, and listed in SigmaHQ's own README. It matches payloads and patterns at the agent layer.

This pack works a layer down, on normalised events after they reach the SIEM: session thresholds, first-seen tool for an agent identity, retrieval-volume anomalies, denied tool calls above a per-session count, dormancy windows. Complementary, not competing.

## What's here

| File | Detects | False-positive note |
| --- | --- | --- |
| _(rules land once the field set is settled)_ | | |

Every rule ships with its false-positive note. A pack without one reads as untested, because it is.

## The limit

These fire after the tool call, not before it — prevention lives in `agent-policy-pack`, and it bounds rather than prevents.

Dormancy makes the timing worse. A payload can sit in a document store for weeks before retrieval pulls it into context, so the log that matters was written long before the alert. Correlation windows sized for intrusion-time detection will miss it.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```