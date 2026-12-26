## list of features

this is everything aegoria can do, grouped by what you would use it for. each repo has its own, more detailed list:

- [aegoria-rust](https://github.com/aegoria/aegoria-rust/blob/main/list-of-features.md): the detection engine
- [ai-model](https://github.com/aegoria/ai-model/blob/main/list-of-features.md): the second opinion and the pipeline
- [aegoria-monitoring-dashboard](https://github.com/aegoria/aegoria-monitoring-dashboard/blob/main/list-of-features.md): the storage and the console

## running it

### one command for everything

the `./aegoria` script in this repo runs the whole project, so nobody has to remember three sets of commands.

- `./aegoria setup` clones the three repos, builds them, and writes a `.env` file with fresh passwords
- `./aegoria up` starts the engine, the ai service, the api and the console, and `./aegoria down` stops only what it started
- `./aegoria demo` sends the sample logs through once
- `./aegoria attack` writes a harmless, made up attack into a log file line by line, so you can watch an incident grow live
- `./aegoria watch` keeps analyzing the logs for as long as it runs
- `./aegoria import` brings in real logs, either a public dataset or your own files
- `./aegoria status` and `./aegoria logs <service>` show what is running and what it last printed
- `./aegoria check` sends the sample logs through the running system and checks every step on the way
- `./aegoria test` runs the tests of all three repos, and `./aegoria update` pulls the newest version of each

### docker

- `./aegoria setup --docker` then `docker compose up` runs everything in containers, with postgres included
- `docker compose run --rm attack` plays the fake attack inside docker
- it works on mac and linux directly, and on windows through wsl or docker

## finding attacks

### the engine

- reads syslog and auth logs in the classic, iso and rfc 5424 formats, journald, auditd, and the access logs of nginx and apache
- 30 rules for logins, break ins, websites, privileges, dangerous commands, attack tools, network scans and forged log entries
- every finding is tied to a [mitre att&ck](https://attack.mitre.org) technique and keeps the log lines that prove it
- findings from the same place and time become one incident, so one attack is one story and not forty alerts
- each incident gets a title, a score out of 100, the stages it reached and advice on what to do
- strangers who only guessed at passwords are grouped into calm background incidents, so they do not bury the real ones
- follows log files live, and keeps going when they are rotated

### the second opinion

- a model learns what is normal on your system and says how unusual each event was, with its reasons
- 20 extra rules cover windows events that the engine does not read
- the model never learns from anything a rule objected to, so nobody can slowly teach it that an attack is normal
- it tests itself on 15 known attacks and stops learning if it no longer recognizes them
- every run also produces a pdf report

## working on incidents

### the console

- an overview with the risk score, its history, activity over two weeks and what needs attention
- incidents with their stages, a timeline, the evidence, the ai view, notes and a downloadable report
- alerts, logs, devices, addresses and past reports, each with filters and detail pages
- search everything with `/` or ctrl k, and share a filtered view by copying the address
- it updates by itself while an attack is going on

### investigating

- one click checks the stored logs: did anyone get in, had that account used that address before, did it keep using it, what happened in the next 24 hours, and what else is connected
- a first opinion (real attack, false alarm or expected activity) with the reasons behind it
- what real attackers who did the same went on to do, and whether this system would notice
- a checklist where every step is recorded with who did it, ending in a verdict
- a blocklist of addresses that kept failing, ready to download

### working together

- everybody has an account: readers see everything, analysts work on incidents, admins also look after accounts
- a second factor for whoever wants one, and a warning when somebody had the right password but no right code
- wrong passwords slow a guesser down without locking anyone else out
- a record of who did what, which the console can add to but not change

## knowing what attacks look like

- the techniques, defenses, real attacks, groups and tools of mitre att&ck 20.1, built into the console
- 54 real attacks told step by step, 174 groups, 841 pieces of malware and tools, and the 1,699 published reports they come from
- every incident points to the real attacks and groups that used the same techniques

## real data

- `secrepo`: a real server on the internet in 2014, mostly strangers guessing passwords
- `loghub-ssh`: four weeks of a lab's ssh server, about 655,000 lines
- `loghub-linux`: nine months of an old linux server
- your own logs, with `./aegoria import <file or folder> --name <name>`
- every download is checked against a pinned checksum, imports are tagged, the model does not learn from them, and `--remove` takes them out again

## safety and privacy

- everything runs on your own machine: no cloud, nothing to sign up for, no api keys
- the services listen on localhost only
- the console needs a sign in, and the pipeline needs a shared token to send reports
- public screenshots and sample data only use addresses reserved for documentation

## quality

- every repo has its own tests and runs them on every pull request
- this repo tests all three together every monday, and on every change to it
- each repo has a readme and a walkthrough that explain it in plain words
