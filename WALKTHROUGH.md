created, written and tested by **Anshuman Krishna YADAV** and **Orlando KODJO**.

## aegoria walkthrough

a short tour of the whole project: how to start it, what each part does, and how to explain it.

## 1. run it

with docker:

```bash
git clone https://github.com/aegoria/.github.git aegoria && cd aegoria
./aegoria setup --docker
docker compose up --build -d
docker compose run --rm attack      # a made up attack, written into a log file line by line
```

open **http://localhost:8080** and sign in as `admin`. the password is `ADMIN_PASSWORD` in the `.env` file. for everybody else, add an account on the **team** page.

without docker (needs rust, node 20, python 3.10 and postgres):

```bash
./aegoria setup        # once: installs everything and writes .env
./aegoria up           # starts the four services, console on http://localhost:5173
./aegoria demo         # sends the sample logs through once
./aegoria attack       # or: watch a made up attack happen live
./aegoria down         # stops everything
```

real logs, downloaded and checked first:

```bash
./aegoria import secrepo          # a real server on the internet, 2014
./aegoria import loghub-ssh       # a lab's ssh server, four weeks
./aegoria import --remove secrepo # takes an import out again
```

## 2. the idea in one sentence

aegoria reads a computer's logs, finds attacks in them, and tells each attack as one story: what happened, how far it got, the lines that prove it, and what to do.

## 3. the three parts

| part | language | job | port |
| :-- | :-- | :-- | :-- |
| [aegoria-rust](https://github.com/aegoria/aegoria-rust) | rust | reads the logs and finds attacks with rules | 3000 |
| [ai-model](https://github.com/aegoria/ai-model) | python | knows what is normal and gives a second opinion | 5001 |
| [aegoria-monitoring-dashboard](https://github.com/aegoria/aegoria-monitoring-dashboard) | node, react, postgres | stores everything and shows it | 3001 (api), 5173 or 8080 (console) |

this repo holds only the glue: the `./aegoria` script, `docker-compose.yml`, and this walkthrough.

```mermaid
flowchart LR
    logs[(log files)] --> rust[aegoria-rust<br/>what happened]
    rust -- report --> ai[ai-model<br/>how unusual]
    ai -- report with opinions --> api[dashboard api]
    api --> db[(postgres)]
    api -- live updates --> web[console in the browser]
    ai --> pdf[pdf report]
```

## 4. the pipeline, step by step

1. **a log line comes in.** for example `Failed password for root from 203.0.113.66`.
2. **the engine turns it into an event**: time, host, user, address, what happened.
3. **rules look at all events in time order** and raise **findings**. 24 failed logins from one address are one finding: "brute force".
4. **findings that belong together become one incident.** a port scan, the guessing, the login that worked and the new admin account are one attack, not four alerts.
5. **every finding gets a mitre att&ck technique**, the shared language of security people. brute force is T1110.
6. **the ai model scores every event** and says whether it agrees, with reasons like "new user on this host".
7. **the dashboard stores it**, and the console shows it a moment later, without a reload.

```mermaid
sequenceDiagram
    participant L as log files
    participant R as rust engine
    participant A as ai model
    participant D as dashboard api
    participant C as console
    L->>R: new lines
    R->>R: events, findings, incidents
    R->>A: report
    A->>A: score every event
    A->>D: report with opinions
    D->>D: store, skip what is already there
    D-->>C: "something changed"
    C->>D: fetch the new data
```

the same log always gives the same ids. that is why reading a log twice, or following it live, never shows anything twice.

## 5. the words

| word | means | example |
| :-- | :-- | :-- |
| event | one log line, understood | backup logged in from 203.0.113.66 |
| finding | one suspicious behaviour, with its proof | password spraying from 203.0.113.66 |
| incident | one whole attack, made of findings | host takeover on web-prod-01 |
| technique | the att&ck name for a step | T1110.003 password spraying |
| stage | where in an attack a step is | initial access, privilege escalation |
| background | strangers who only guessed and got nowhere | 42 addresses, nobody got in |
| import | logs from another machine, kept apart | secrepo, loghub-ssh |

## 6. the console, page by page

| page | what it shows |
| :-- | :-- |
| overview | the risk score, activity over two weeks, the open incidents |
| incidents | every attack, the ones that need work first |
| incident | how far it got, a timeline, the log lines, what to do, the ai's view, similar real attacks |
| alerts | single findings, also the ones only the ai model objected to |
| techniques | everything found, sorted into the att&ck stages |
| cases | 54 real attacks that were investigated and published, step by step |
| groups | 174 groups behind real attacks and what they are known to do |
| library | the 1,699 published reports behind the cases and groups |
| addresses | everyone who logged in or tried to, plus a blocklist to download |
| logs, devices, reports | the raw events, the machines, and every pipeline run |
| system | whether every part is up, the model's health, imports, data sources |
| team | who may sign in and as what, and the record of who did what. for admins |
| your account | your password, a second factor, and where you are signed in |

## 7. what investigate does

press **investigate** on an incident and the dashboard does the first hour of work:

| question | how it answers |
| :-- | :-- |
| did anyone get in? | looks for logins that worked from the incident's addresses |
| had that account used that address before? | counts earlier logins from the same place |
| did it keep using it later? | an owner comes back, an attacker usually does not |
| what happened in the next 24 hours? | everything those accounts and addresses did afterwards |
| is it part of something bigger? | other incidents with the same address, account or host |
| what comes next? | what real attackers who did the same went on to do |

from that it gives a **first opinion** (real attack, false alarm or expected activity) and its reasons. the advice turns into a **checklist**, each tick is recorded with who and when, and the incident is closed with a **verdict**. the **report** button downloads all of it as a file.

a real example from the ssh log: the account `curi` failed a few times from a new address and then got in. that looks like a break in. but `curi` kept logging in from that address afterwards and did nothing else, so the first opinion is "false alarm, probably the owner mistyped. ask them."

## 8. where the real data comes from

| source | what | licence | shipped? |
| :-- | :-- | :-- | :-- |
| mitre att&ck 20.1 | techniques, cases, groups, tools, report list | free with mitre's notice | yes, in the dashboard |
| security repo | a real server's auth log, 2014 | cc by 4.0 | no, downloaded on demand |
| loghub | an ssh server and a linux server | cc by 4.0 | no, downloaded on demand |

downloads are checked against a fixed checksum before anything reads them, and they never go into git, because they contain real addresses.

## 9. explaining it in two minutes

1. **the problem:** a server writes thousands of log lines a day. an attack is hidden in there, spread over many lines.
2. **step one, rules:** the rust engine knows what attacks look like and finds them. it is fast and predictable.
3. **step two, normal:** the ai model learns what is normal on this machine and says how strange each event is. it never learns from attacks, so nobody can teach it that an attack is fine.
4. **step three, the story:** steps that belong together become one incident, told in order, with proof.
5. **step four, the work:** investigate answers the first questions for you and suggests a verdict. you decide.
6. **real world:** it was tested on real public logs and compares every incident with real published attacks.

## 10. good to know

- everything runs on your own machine. no cloud, nothing to sign up for, no api keys.
- `./aegoria check` sends the sample logs through the running system and checks every step.
- `./aegoria test` runs the tests of all three repos.
- it is a student project from silicon days 2026 (garageisep). the rules were written for sample logs, public datasets and common linux tools, not tested on a busy production server.
