# Module 6: Final Project

## Learning Objectives

- Apply the complete AI-assisted development workflow end-to-end
- Demonstrate TDD/BDD discipline with CI/CD evidence
- Build professional documentation with Sphinx and GitHub Pages
- Deliver a complete, tested, documented, and deployable kata project
- (Bonus) Automate the story loop with an orchestrator agent that drives the TDD/BDD agent

## Overview

The final project brings together everything from Modules 1–5. You will
complete your coding kata using all AI agents, with full TDD discipline,
CI/CD pipelines, and professional documentation.

## Project Requirements

> **⚠️ PR Reviews:** During the project phase, do NOT request instructor
> review on every story PR. Merge your own story PRs as you go. Only add
> the instructor as reviewer on your **final Module 6 PR** when everything
> is complete and ready for grading.

### 1. Complete All User Stories

Use your AI agents to implement **all remaining kata user stories**.

**IMPORTANT**: Before starting, fix your `requirements-agent` to enforce
localhost Docker deployment and regenerate all INFRA scenarios.

Follow the implementation order for each story: INFRA → BE → FE → E2E

### 2. TDD Discipline with CI/CD Evidence

- Practice RED → GREEN → REFACTOR cycles
- **Commit on every GREEN stage** — CI/CD must show this evidence
- Each commit references the Story/Scenario ID
- CI/CD pipeline triggers on every push with passing tests

### 3. Organize Documentation

Move your `architecture/` folder under `docs/` (if not already there):

```text
docs/
├── architecture/     # All arc42 chapters + diagrams
└── user-stories/     # Story inventory + all bundles
```

### 4. Sphinx Documentation Site

Build a static documentation site that includes:

- Project README
- Architecture documentation (all arc42 chapters)
- User Stories (inventory + all story bundles)

**Starter files** are provided in `modules/module-6-project/starter/`.
Copy them to your `docs/` folder and customize:

```bash
cp -r modules/module-6-project/starter/* docs/
```

Then edit `docs/conf.py` (project name, author, GitHub URL) and
`docs/index.rst` (add your architecture chapters and user story files).

See `modules/module-6-project/starter/README.md` for detailed setup
instructions.

> **Optional:** Create a Sphinx agent (`.kiro/agents/sphinx-agent.json` for
> Kiro, `.opencode/agents/sphinx-agent.md` for OpenCode) to help you maintain
> the documentation site.

### 5. Documentation CI/CD Pipeline

A starter workflow is provided at `modules/module-6-project/starter/docs-deploy.yml`.

```bash
mkdir -p .github/workflows
cp modules/module-6-project/starter/docs-deploy.yml .github/workflows/
```

Then enable GitHub Pages:

```bash
gh api repos/{owner}/{repo}/pages -X PUT -f build_type=workflow
```

Or manually: **Settings → Pages → Source → GitHub Actions**.

The workflow triggers on `README.md` and `docs/**` changes, builds the
Sphinx site, and deploys to GitHub Pages.

### 6. Professional README

Once all stories are implemented and tests pass, create a root `README.md`:

- Project title and description
- What the kata solves
- Tech stack and architecture overview
- How to build and run locally (`docker build` + `docker run`)
- How to run tests
- Link to live Sphinx documentation site
- Project structure overview
- Author information

### 7. License

Add a `LICENSE` file (MIT recommended) to the repository root.

### 8. Bonus: Story Orchestrator Agent (Optional)

Build an agent that runs the story loop for you. The orchestrator reads the
story inventory, picks the next unimplemented story, feeds it to the TDD/BDD
agent, waits until every scenario of that story is GREEN, marks it complete,
and moves to the next story. It stops when the queue is empty or a scenario
fails.

The orchestrator does not write code itself. It coordinates the TDD/BDD agent
and enforces the same discipline: one story at a time, one commit per GREEN
scenario, no RED commits, no skipping a failing story.

Create it at `.kiro/agents/story-orchestrator.json` (Kiro) or
`.opencode/agents/story-orchestrator.md` (OpenCode). A useful run provides:

- The ordered story queue and the next selected story
- A transcript of the orchestrator handing each story to the TDD/BDD agent
- The updated `docs/user-stories/README.md` with completed stories
- A dry-run mode that lists the queue without changing files
- A clean stop with the failing Scenario ID when something goes wrong

Add a short description and the run log to your final PR. This is optional
and does not replace any requirement in Parts 1–5.

## Timeline

| Day | Activity |
|-----|----------|
| Mon 30.11. | Project consultation (not mandatory) |
| Wed 02.12. | Project consultation (not mandatory) |
| **Fri 04.12.** | **Project presentations + final test (mandatory)** |

## Grading (45 pts)

| Criterion | Points |
|-----------|--------|
| Kata is functional (`docker build && docker run`) | 15 |
| All user stories implemented (tests GREEN) | 10 |
| TDD discipline visible in CI/CD history | 10 |
| Sphinx documentation site on GitHub Pages | 5 |
| Professional README + LICENSE | 5 |

**Bonus:** A working story orchestrator agent adds +5 points on top of the 45.

## Deliverables

- [ ] PR with all implemented user stories
- [ ] Kata functional: `docker build && docker run`
- [ ] CI/CD pipeline showing TDD commit history
- [ ] Live Sphinx documentation site
- [ ] Documentation CI/CD workflow deploying to GitHub Pages
- [ ] Professional README + LICENSE
- [ ] (Bonus) Story orchestrator config and run log
