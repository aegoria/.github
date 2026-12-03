# aegoria

aegoria is a small security telemetry pipeline. it reads system logs, flags suspicious activity, scores it with a couple of machine learning models, and stores the result in a dashboard where you can go through alerts and events. each run also produces a pdf report.

we started it at silicon days 2026 (garageisep) and kept working on it afterwards. it is a student project, not a product, but every part of it runs and the parts talk to each other.

## how the pieces fit

```mermaid
flowchart LR
    logs[(system logs)] --> rust[aegoria-rust<br/>port 3000]
    rust -- report --> ai[ai-model<br/>port 5001]
    ai -- merged report --> api[dashboard api<br/>port 3001]
    api --> db[(postgres)]
    api --> web[console<br/>port 5173]
    ai --> pdf[pdf report]
```

- [aegoria-rust](https://github.com/aegoria/aegoria-rust) parses syslog and auth logs, looks for things like login bursts, privilege escalation and known offensive tools, and turns it all into a report with a risk score.
- [ai-model](https://github.com/aegoria/ai-model) scores each event with an isolation forest and an online svm, checks it against a set of mitre att&ck rules, and raises alerts. it also holds the script that runs the whole pipeline.
- [aegoria-monitoring-dashboard](https://github.com/aegoria/aegoria-monitoring-dashboard) stores reports in postgres and has the web console for reading them.

## running it locally

clone the three repos into the same folder, then start each service in its own terminal:

```bash
cd aegoria-rust && cargo run
cd ai-model && python -m uvicorn drift_detector.api_server:app --port 5001
cd aegoria-monitoring-dashboard && npm run setup && npm run dev:api
cd aegoria-monitoring-dashboard && npm run dev:web
```

and run the pipeline:

```bash
cd ai-model && python run_aegoria_demo.py --demo
```

`--demo` uses the sample logs that ship with the rust engine, so you don't need real logs to try it. the dashboard and the pipeline script share a token (`AEGORIA_INGEST_TOKEN`); each repo's readme explains its own settings.

## team

orlando, anshuman, jean-michel, jiahe and linfeng.
