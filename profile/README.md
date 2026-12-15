## aegoria

aegoria reads system logs, works out when someone is attacking, and tells the story in one place: what happened, how far they got, the log lines that prove it, and what to do next. everything runs on your own machine.

![an incident in the console](https://raw.githubusercontent.com/aegoria/aegoria-monitoring-dashboard/main/docs/incident.png)

- [aegoria-rust](https://github.com/aegoria/aegoria-rust) reads the logs, finds attacks and groups them into incidents
- [ai-model](https://github.com/aegoria/ai-model) learns what is normal and gives a second opinion on every finding
- [aegoria-monitoring-dashboard](https://github.com/aegoria/aegoria-monitoring-dashboard) stores everything and has the console

to try all of it, with docker, git and python:

```bash
git clone https://github.com/aegoria/.github.git aegoria && cd aegoria
./aegoria setup --docker
docker compose up --build -d
docker compose run --rm attack      # a made up attack, to watch arrive
```

then open http://localhost:8080. [more about how it works](https://github.com/aegoria/.github#readme).

a student project by orlando, anshuman, jean-michel, jiahe and linfeng, started at silicon days 2026 (garageisep).
