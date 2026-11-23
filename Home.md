# PlayNYU

[![Build Status](https://app.travis-ci.com/gcivil-nyu-org/team4-mon-fall26.svg?branch=main)](https://app.travis-ci.com/gcivil-nyu-org/team4-mon-fall26)

PlayNYU is a web platform for NYU intramural sports. Verified NYU students keep a player profile, join teams, see schedules and facilities, and follow scores and standings across seasons. League Admins set up sports and seasons, schedule matches and moderate.

It is built by Team 4 (Monday section, Fall 2026) as a single Django application with a PostgreSQL database, deployed on AWS Elastic Beanstalk.

## Try it

| Site | Link | Deploys from |
|---|---|---|
| Production | [Open PlayNYU](http://playnyu-prod.eba-ax4phmwp.us-east-2.elasticbeanstalk.com/) | `main` |
| Testing | [Open the testing site](http://playnyu-test.eba-t3ythqtj.us-east-2.elasticbeanstalk.com/) | `testing` |

## What you can do

- **Accounts and profiles:** sign up with an NYU email, verify it, and keep a player profile.
- **Teams:** create or join a team, manage its roster, or sign up as a free agent.
- **Matches:** see the schedule, scores, stats and standings.
- **Facilities:** browse NYU and NYC athletic facilities on a map.
- **Community:** team, direct and group chat, forums and match comments, with blocking and reporting.
- **League administration:** set up sports, seasons and divisions, generate round-robin schedules, moderate, and review the audit log.

## Wiki pages

| Page | What it covers |
|---|---|
| [High Level Analysis](https://github.com/gcivil-nyu-org/team4-mon-fall26/wiki/High%E2%80%90Level%E2%80%90Analysis) | Overview, context diagram, personas, epics and the E1 user stories |
| [High Level Design](https://github.com/gcivil-nyu-org/team4-mon-fall26/wiki/High-Level-Design) | Sequence diagrams and user stories for epic E1 (accounts, verification and profiles) |

These pages were written in October 2026. For current behavior and plans, use the project docs below.

## Project docs

| Doc | Use it for |
|---|---|
| [README](https://github.com/gcivil-nyu-org/team4-mon-fall26#readme) | Local setup, tests, CI and deployment |
| [Workflow](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/WORKFLOW.md) | Branches, pull requests and the definition of done |
| [Plan](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/PLAN.md) | Progress by epic and what remains |
| [Design system](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/DESIGN.md) | UI components and page recipes |
| [Database](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/DATABASE.md) | Database setup, migrations and testing on Postgres |
| [Facility data](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/DATA.md) | Facility dataset, import and data quality |
| [E2 contract](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/E2_CONTRACT.md) | Rules for sports, event types, seasons and divisions |
| [Ideas](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/IDEAS.md) | Feature backlog |

## Contributing

Work lands on `testing` through a pull request. Tested changes are then merged into `main`. Start with the [workflow doc](https://github.com/gcivil-nyu-org/team4-mon-fall26/blob/main/docs/WORKFLOW.md), and see the [issues](https://github.com/gcivil-nyu-org/team4-mon-fall26/issues) for open work.
