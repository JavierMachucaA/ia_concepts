# 7 — 🛰️ Integrations, Monitoring, and Defense Module

> 🎯 **Goal:** connect the harness to your tools, **see** what the agents do, and protect your products from other AIs.

> ⚖️ **Defense only.** Test only systems that are yours or that you have written permission to test. Do not attack back.

## 📖 Theory

| # | Topic | Question it answers |
|---|---|---|
| 1 | [Integrations](7.1-theory/1-integrations.md) | How does the harness connect to other systems? |
| 2 | [Monitoring and awareness](7.1-theory/2-monitoring-awareness.md) | How do I know what is happening? |
| 3 | [Threats from AI](7.1-theory/3-ai-threats.md) | How can another AI affect my product? |
| 4 | [Defense layers](7.1-theory/4-defense-layers.md) | What stops it? |

## 🧪 Practice

| # | Topic | Use it to |
|---|---|---|
| 1 | [Connect monitoring](7.2-practice/1-connect-monitoring.md) | Send harness events to an open source collector |
| 2 | [Defense plan](7.2-practice/2-defense-plan.md) | Protect a product in 30, 60, and 90 days |
| 3 | [Incident playbook](7.2-practice/3-incident-playbook.md) | Know what to do when something happens |
| 4 | [Team awareness](7.2-practice/4-team-awareness.md) | Prepare people, not only systems |

## 🗺️ Two sides of the same problem

```mermaid
flowchart LR
    subgraph IN["🏠 Inside: my agents"]
        A["Harness"] --> B["Telemetry"]
    end
    subgraph OUT["🌍 Outside: other AIs"]
        C["Bots and agents"] --> D["My product"]
        D --> E["Logs"]
    end
    B --> F["📊 Monitoring<br/>and alerts"]
    E --> F
    F --> G["🚨 Response"]
```
