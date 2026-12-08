# DevOps / SRE Training

Learning log for the **DevOps-SRE-Training** channel on Pluralsight: notes, commands and hands-on work, organised by topic.

## Progress

### Docker and Kubernetes

- [x] [Getting Started with Docker](docker/01-getting-started-with-docker/notes.md) (1h 39m)
- [x] [Docker for Software Development: Docker Foundations](docker/02-docker-foundations/notes.md) (1h 30m)
- [x] [Docker and Kubernetes: The Big Picture](docker/03-docker-and-kubernetes-the-big-picture/notes.md) (1h 47m)

### Linux path: courses

- [x] [Welcome to the Linux Grep Command](linux/courses/01-welcome-to-the-linux-grep-command/notes.md) (13m 12s)
- [x] [Operational Pattern Matching with the Linux Grep Command](linux/courses/02-operational-pattern-matching-with-the-linux-grep-command/notes.md) (45m)
- [x] [Getting Started with Linux](linux/courses/03-getting-started-with-linux/notes.md) (1h 8m)
- [x] [Mastering the Command Line Interface (CLI)](linux/courses/04-mastering-the-command-line-interface/notes.md) (1h 17m)
- [x] [System Management and File Security](linux/courses/05-system-management-and-file-security/notes.md) (1h 37m)
- [x] [Networking, Packages, and Automation Basics](linux/courses/06-networking-packages-and-automation-basics/notes.md) (1h 47m)

### Linux path: desktop labs

- [x] [Get Started with Linux](linux/labs/01-get-started-with-linux/lab.md) (1h 0m)
- [x] [Use Basic Commands for the Linux Command Line](linux/labs/02-use-basic-commands-for-the-linux-command-line/lab.md) (1h 15m)
- [x] [Operational Pattern Matching with the Linux Grep Command](linux/labs/03-operational-pattern-matching-with-the-linux-grep-command/lab.md) (45m)
- [x] [Perform Basic Linux System Administration](linux/labs/04-perform-basic-linux-system-administration/lab.md) (1h 15m)
- [ ] [Linux Privilege Escalation](linux/labs/05-linux-privilege-escalation/lab.md) (2h 0m) (not started)
- [ ] [Manage Docker on Linux Servers](linux/labs/06-manage-docker-on-linux-servers/lab.md) (TBD) (check status)

### DevOps Foundations path (20h 44m)

- [ ] Devops foundations: core concepts and fundamentals
- [ ] Version Control
- [ ] Containers and Orchestration
- [ ] Continous Integration and Delivery

## Repo layout

```
devops-sre-training/
├── README.md
├── docker/<nn>-<course>/            # notes.md + examples/
├── linux/courses/<nn>-<course>/     # notes.md + examples/
├── linux/labs/<nn>-<lab>/           # lab.md
└── devops-foundations/
```

## Conventions

- Notes are in my own words: no copied slides, transcripts or course files.
- No secrets in the repo (keys, tokens, `.env` files).
- One commit per course or lab, e.g. `docker: add notes for Getting Started with Docker`.
