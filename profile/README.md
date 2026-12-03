<div align="center">

<img src="https://raw.githubusercontent.com/aegoria/aegoria-monitoring-dashboard/main/frontend/public/mark.png" width="96" alt="aegoria" />

# aegoria

**observe. detect. protect.**

a security telemetry pipeline: raw system logs in, a scored, explained and stored security report out.

![rust](https://img.shields.io/badge/engine-rust%20%2F%20axum-141412?style=flat-square&labelColor=0b0b0a)
![python](https://img.shields.io/badge/ai-python%20%2F%20fastapi-141412?style=flat-square&labelColor=0b0b0a)
![node](https://img.shields.io/badge/api-node%20%2F%20express-141412?style=flat-square&labelColor=0b0b0a)
![react](https://img.shields.io/badge/console-react%20%2F%20vite-141412?style=flat-square&labelColor=0b0b0a)
![postgres](https://img.shields.io/badge/store-postgresql-141412?style=flat-square&labelColor=0b0b0a)

</div>

---

## the pipeline

```mermaid
flowchart LR
    logs[(system logs)] --> rust
    subgraph rust [aegoria-rust :3000]
        direction TB
        r1[parse] --> r2[detect] --> r3[correlate] --> r4[score]
    end
    rust -- security report --> ai
    subgraph ai [ai-model :5001]
        direction TB
        a1[ml scoring] --> a2[mitre rules] --> a3[alerts]
    end
    ai -- merged report --> api
    subgraph dash [aegoria-monitoring-dashboard]
        direction TB
        api[api :3001] --> db[(postgres)]
        api --> web[console :5173]
    end
    ai -. pdf .-> pdf[/final report/]
```

one command in `ai-model` drives the whole chain: it scans with the rust engine, sends the report to the ai service, merges both, stores the result in the dashboard and writes a pdf.

---

## repositories

| repo | layer | what it does |
| :-- | :-- | :-- |
| [**aegoria-rust**](https://github.com/aegoria/aegoria-rust) | detection | parses syslog and auth logs into telemetry events, finds login bursts, privilege escalation, offensive tools and network anomalies, rebuilds the attack timeline and scores risk. about 3 ms for 10k events. |
| [**ai-model**](https://github.com/aegoria/ai-model) | analysis | scores every event with an isolation forest and an online svm, evaluates 18 mitre att&ck rules, raises and correlates alerts, and audits its own model weekly for poisoning. also holds the orchestrator and the pdf generator. |
| [**aegoria-monitoring-dashboard**](https://github.com/aegoria/aegoria-monitoring-dashboard) | storage and console | an express api over postgres with signed sessions and token protected ingest, plus a react console for risk, alerts, logs, devices and reports. |

---

## run it

check the three repos out side by side, then:

| | terminal | command |
| :-: | :-- | :-- |
| 1 | rust engine | `cd aegoria-rust && cargo build && cargo run` |
| 2 | ai service | `cd ai-model && python -m uvicorn drift_detector.api_server:app --port 5001` |
| 3 | dashboard api | `cd aegoria-monitoring-dashboard && npm run setup && npm run dev:api` |
| 4 | console | `cd aegoria-monitoring-dashboard && npm run dev:web` |
| 5 | pipeline | `cd ai-model && python run_aegoria_demo.py --demo` |

`--demo` uses the synthetic dataset bundled with the rust engine, so no live logs are needed. the dashboard and the orchestrator share one secret, `AEGORIA_INGEST_TOKEN`; each repo's readme lists its settings.

---

## what comes out

| output | where |
| :-- | :-- |
| merged security report | postgres, browsable at `localhost:5173/reports` |
| timeline events as audit logs | console, `logs` and `devices` pages |
| ai alerts with a status workflow | console, `alerts` page |
| pdf report | `ai-model/reports/aegoria_final_report.pdf` |
| short summary | the terminal that ran the pipeline |

---

## why it is built this way

most security tools are either plain log viewers or black boxes. aegoria tries to be neither. the rust engine gives fast, readable rules. the ai layer adds probabilistic scoring that learns from what it sees, and a second model checks whether the first one has been tampered with. every piece talks plain http and json, so each one runs alone or can be swapped out.

---

## team

built by orlando, anshuman, jean-michel, jiahe and linfeng, across security, backend, machine learning and frontend work. it started as a hackathon project at silicon days 2026, hosted by garageisep, and grew into a system that runs end to end.

it is not a commercial product and there is plenty we would do differently next time. but it works, it connects, and it turns real logs into real findings.
