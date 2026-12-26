## aegoria

aegoria reads system logs, works out when someone is attacking, and tells the story in one place: what happened, how far they got, the log lines that prove it, and what to do next. everything runs on your own machine. no cloud, nothing to sign up for, no api keys.

![an incident in the console](https://raw.githubusercontent.com/aegoria/aegoria-monitoring-dashboard/main/docs/incident.png)

we started it at silicon days 2026 (garageisep) and kept working on it afterwards. it is a student project, not a product, but every part of it runs and the parts talk to each other.

## try it

with docker, git and python:

```bash
git clone https://github.com/aegoria/.github.git aegoria && cd aegoria
./aegoria setup --docker
docker compose up --build -d
docker compose run --rm attack
```

open http://localhost:8080 and sign in as `admin`, with the `ADMIN_PASSWORD` from the `.env` file that setup wrote. the last command writes a made up attack into a log file, line by line, and you can watch the incident grow. nothing is really attacked.

without docker you need rust, node 20, python 3.10 and postgres:

```bash
./aegoria setup
./aegoria up          # http://localhost:5173
./aegoria attack
```

`./aegoria` on its own lists the other commands, like `demo`, `import`, `status`, `logs`, `test` and `down`. it works on mac and linux. on windows, use wsl or docker.

## how the pieces fit

```mermaid
flowchart LR
    logs[(system logs)] --> rust[aegoria-rust<br/>what happened]
    rust -- findings and incidents --> ai[ai-model<br/>how unusual it was]
    ai -- merged report --> api[dashboard api]
    api --> db[(postgres)]
    api -- live updates --> web[console]
    ai --> pdf[pdf report]
```

| | what it does | built with |
| :-- | :-- | :-- |
| [aegoria-rust](https://github.com/aegoria/aegoria-rust) | reads syslog, auth logs, journald, auditd and the access logs of web servers, finds attacks with rules, and groups what belongs together into incidents | rust, axum |
| [ai-model](https://github.com/aegoria/ai-model) | learns what is normal on the system and gives a second opinion on every finding. also runs the pipeline and writes the pdf | python, scikit-learn, fastapi |
| [aegoria-monitoring-dashboard](https://github.com/aegoria/aegoria-monitoring-dashboard) | stores everything, and has the console for working on incidents | node, postgres, react |

three ideas hold it together:

**an attack is one incident, not forty alerts.** a port scan, 24 failed logins, one that worked and a new admin account are the same story if they come from the same place. the engine tells it as one, with the [mitre att&ck](https://attack.mitre.org) technique of every step.

**rules decide, the model advises.** the rules are predictable and can be read. the model catches what nobody wrote a rule for, and always says why. it doesn't learn from anything a rule objected to, which makes it hard to teach it that an attack is normal.

**the same log always gives the same result.** events, findings and incidents get ids computed from their content. that is why a log can be read twice, or followed live, without anything showing up twice.

## watching real logs

set `AEGORIA_SYSLOG_PATH` and `AEGORIA_AUTHLOG_PATH` in `.env` (with docker, `AEGORIA_LOG_DIR=/var/log`), start it, and run `./aegoria watch`. the user running it has to be allowed to read the files.

other logs come on top with `AEGORIA_EXTRA_LOGS`, separated by commas: the access log of nginx or apache, `/var/log/audit/audit.log`, or a file that `journalctl -f -o json` writes to. with docker they are the paths inside, such as `/logs/nginx/access.log`. the [engine's readme](https://github.com/aegoria/aegoria-rust#log-formats) says what each of them needs.

## with others

the account from `.env` is an admin. on the **team** page it adds everybody else, as a reader, an analyst or another admin, and they choose their own password with a link.

the console is only published on this machine. to open it to others, put something that speaks https in front of it, such as caddy, or passwords travel readable.

wrong passwords are counted for the address they come from, so that nobody can lock a colleague out. docker desktop, on mac and windows, hides that address even from the console's own web server, and so does a proxy on the same machine. everybody counts as one place then: after 20 wrong passwords in a quarter of an hour, browsers that never signed in before have to wait. the ones that did are told apart by a token of their own, and still get in.

## real attacks

to see what it makes of a real server, `./aegoria import secrepo` downloads the auth log that [security repo](https://www.secrepo.com) published of a server on the internet in december 2014 (86,839 lines, cc by 4.0, mike sconzo), checks it against a pinned checksum, and runs it through everything. it is mostly strangers guessing passwords, and the engine puts them into a few background incidents per day instead of hundreds of attacks. two more real logs come from [loghub](https://zenodo.org/records/8196385) (cc by 4.0): `loghub-ssh`, four weeks of a lab's ssh server (655,146 lines), and `loghub-linux`, nine months of an old linux server. logs of your own come in the same way, with `./aegoria import <file or folder> --name <name>`. imports are tagged, the model does not learn from them, and `./aegoria import --remove <name>` takes them out again without touching anything else.

the console also knows what attacks really look like, from [mitre att&ck](https://attack.mitre.org) 20.1: 54 investigated attacks, 174 groups behind attacks, 841 pieces of malware and tools, and the 1,699 published reports they come from. **investigate** on an incident uses all of it: it checks in the logs whether anyone got in and whether the address was one the account always uses, gives a first opinion with its reasons, says what attackers who did the same went on to do, and turns the advice into a checklist that ends in a verdict.

[WALKTHROUGH.md](WALKTHROUGH.md) explains the whole project step by step, and [list-of-features.md](list-of-features.md) lists everything it can do. each repo has both for its own part.

before you rely on it: the rules were written for sample logs, one public dataset and common linux tools, and nobody has tested it on a busy production server.

## working on it

setup clones the three repos into this folder. each keeps its own history, tests and readme. this repo holds only what connects them. to try something that is not merged yet, `./aegoria setup --branch <name>` takes that branch of every repo that has it.

```bash
./aegoria test        # the tests of all three
./aegoria check       # sends the sample logs through the running system and verifies each step
./aegoria update      # pull everything
```

## team

orlando, anshuman, jean-michel, jiahe and linfeng.
