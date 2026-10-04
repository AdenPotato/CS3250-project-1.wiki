> Mirrored from [`docs/README.md`](https://github.com/AdenPotato/CS3250-project-1/blob/dev/docs/README.md) in the repository. Edit it there, not here - this page is overwritten on the next sync.

The hub. This page links; the content lives in the leaf docs and is defined once.

**The project:** a Flask web app that lets a student record completed courses with letter grades and see their credit-weighted GPA, plus a `gpa_calculator` library published to PyPI. Built for CS3250 under a Waterfall process on a three-week clock. Repo entry point is [AGENTS.md](https://github.com/AdenPotato/CS3250-project-1/blob/dev/AGENTS.md) (`CLAUDE.md` imports it).

---

## Start here

1. **[requirements.md](Requirements)** - what the app must do. Five requirements, the constraints, and what is out of scope.
2. **[process_protocol.md](Process-Protocol)** - the Waterfall phases, team roles, the testing stance, and the **rubric tracker** that defines done.
3. **[schedule.md](Schedule)** - the dates, the roles, the current phase, and the standing items worth -30 if missed.
4. **[core_protocol.md](Core-Protocol)** - environment setup, how to run it, Python style, branching, commits.
5. **[app_protocol.md](App-Protocol)** - the Flask rules: routes, models, forms, templates, the database.

## protocol/

| File | Purpose |
|---|---|
| [process_protocol.md](Process-Protocol) | Waterfall phases, checkpoint, team roles, testing, rubric tracker. |
| [core_protocol.md](Core-Protocol) | Environment, running the app, Python style, git, commits, PRs. |
| [app_protocol.md](App-Protocol) | Layout, the app object, models, routes, forms, templates, the data load. |

## design/

| File | Purpose |
|---|---|
| [requirements.md](Requirements) | The five requirements, constraints, risks, out of scope. |
| [use_cases.md](Use-Cases) | Actors and eight use cases, behind `uml/use_case.wsd`. |
| [data_model.md](Data-Model) | User, Course, Enrollment, the grade scale, behind `uml/class.wsd`. |
| [routes.md](Routes) | Every route: methods, auth, form, template, and what it does. |
| [gpa_library.md](GPA-Library) | The `gpa_calculator` interface, algorithm, packaging, and PyPI publishing. |
| [ui.md](UI) | Templates, the stylesheet, and what is worth styling. |

## planning/ · testing/ · deployment/

| File | Purpose |
|---|---|
| [schedule.md](Schedule) | Schedule table, team roles, current phase, standing items. |
| [testing/test_log.md](Manual-Test-Log) | The graded manual test table and the coverage checklist. |
| [deployment/docker.md](Deployment-Docker) | The Dockerfile, build and run, the final delivery checklist. |
| [changelog.md](Changelog) | Rolling work log, newest first. |

---

## Wiki

These docs are mirrored to the [GitHub wiki](https://github.com/AdenPotato/CS3250-project-1/wiki) for reading in the browser, with the UML diagrams on one page. **This folder is the source of truth** - the grader clones the repo and the wiki does not come with it, so edit here and re-sync.

```
git clone https://github.com/AdenPotato/CS3250-project-1.wiki.git ../CS3250-project-1.wiki
python docs/sync_wiki.py ../CS3250-project-1.wiki
```

Then review, commit and push from inside the wiki clone. The script overwrites the mirrored pages, the sidebar and the footer, and leaves any other wiki page alone. A teammate pushes it - AI agents do not ([AGENTS.md](https://github.com/AdenPotato/CS3250-project-1/blob/dev/AGENTS.md), rule 7).

---

## Skills

Slash commands, in `.claude/skills/<name>/SKILL.md`, mirrored in `.agents/skills/` for other AI tools.

| Skill | Purpose |
|---|---|
| `/project-status` | Where the project stands: phase, rubric rows, remaining TODOs in the code. |
| `/phase` | Advance the Waterfall phase once its deliverable is actually done. |
| `/new-route` | Scaffold a route with its form, template and test log rows. |
| `/new-model` | Change a model, reset the database, update the class diagram. |
| `/uml` | Write or refresh the PlantUML use case and class diagrams. |
| `/test-log` | Add manual test result rows from a session of testing. |
| `/publish-lib` | Build `gpa_calculator` and publish it to TestPyPI then PyPI. |
| `/deliver` | Build and run the Docker image and walk the delivery checklist. |
| `/log-work` | End-of-day changelog entry. |

## Agents

| Agent | Owns |
|---|---|
| `app` | `src/app/` and `src/gpa_calculator/` - routes, models, forms, the calculation. |
| `ui` | `templates/` and `static/style.css`. |
| `release` | The Dockerfile, PyPI packaging, branch protection, delivery. |

---

## Tree

```
AGENTS.md              entry point and the rules that bind every session
CLAUDE.md              imports AGENTS.md, plus Claude Code notes
docs/
  README.md            this hub
  protocol/            process, core, app
  design/              requirements, use_cases, data_model, routes, gpa_library, ui
  planning/            schedule.md (dates, roles, current phase)
  testing/             test_log.md (the graded manual test table)
  deployment/          docker.md (build, run, final checklist)
  changelog.md         newest-first work log
  sync_wiki.py         mirrors this folder into a clone of the GitHub wiki
.claude/
  agents/              app, ui, release
  skills/              13 slash commands
.agents/               copy of .claude/agents and skills for other AI tools
```
