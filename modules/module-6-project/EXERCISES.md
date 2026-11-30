# Module 6: Final Project — Exercise Checklist

## Part 1: Fix Requirements and Complete Stories

### Step 1: Update Requirements Agent

- [ ] Updated `requirements-agent.json` to enforce Docker deployment (or `.opencode/agents/requirements-agent.md` for OpenCode)
- [ ] INFRA stories reference Docker containers (not Lambda/DynamoDB)
- [ ] Regenerated all INFRA scenarios with updated agent

### Step 2: Implement All User Stories

- [ ] For each story, followed INFRA → BE → FE → E2E order
- [ ] Each scenario has RED → GREEN → REFACTOR cycle
- [ ] Committed on every GREEN stage with Story/Scenario ID reference
- [ ] All E2E scenarios pass
- [ ] All BE scenarios pass
- [ ] All FE scenarios pass (if applicable)
- [ ] All INFRA scenarios pass
- [ ] Kata is functional: `docker build && docker run` works

---

## Part 2: CI/CD Evidence

- [ ] CI/CD pipeline triggers on every push
- [ ] Pipeline history shows incremental GREEN commits
- [ ] No commits with failing tests in history
- [ ] Test names include Story/Scenario IDs
- [ ] All tests have GIVEN-WHEN-THEN comments

---

## Part 3: Documentation

### Step 1: Organize Docs

- [ ] `docs/architecture/` contains all arc42 chapters
- [ ] `docs/user-stories/` contains all story bundles
- [ ] `docs/user-stories/README.md` has story inventory

### Step 2: Build Sphinx Documentation Site

- [ ] Copied starter files to `docs/`: `cp -r modules/module-6-project/starter/* docs/`
- [ ] Updated `docs/conf.py` with project name, author, GitHub URL
- [ ] Updated `docs/index.rst` with architecture chapters and user story files
- [ ] Installed dependencies: `pip install -r docs/requirements.txt`
- [ ] Sphinx site builds locally without errors: `cd docs && make html`
- [ ] (Optional) Sphinx agent created at `.kiro/agents/sphinx-agent.json` (Kiro) or `.opencode/agents/sphinx-agent.md` (OpenCode)

### Step 3: Documentation CI/CD

- [ ] Copied workflow: `mkdir -p .github/workflows && cp modules/module-6-project/starter/docs-deploy.yml .github/workflows/`
- [ ] Enabled GitHub Pages: `gh api repos/{owner}/{repo}/pages -X PUT -f build_type=workflow` (or Settings → Pages → Source → GitHub Actions)
- [ ] Triggers on changes to `README.md` and `docs/**`
- [ ] Builds Sphinx site and deploys to GitHub Pages
- [ ] Documentation site is live at `https://<username>.github.io/<repo>/`

---

## Part 4: Polish

### Step 1: Professional README

- [ ] Project title and description
- [ ] What the kata solves
- [ ] Tech stack and architecture overview
- [ ] How to build and run locally
- [ ] How to run tests
- [ ] Link to Sphinx documentation site
- [ ] Project structure overview
- [ ] Author information

### Step 2: License

- [ ] `LICENSE` file at repository root (MIT recommended)

---

## Part 5: Create Pull Request

- [ ] PR title **must** include `Module 6` (e.g. `#14 [FEAT] Module 6: Final project`)
- [ ] PR body has `Closes #N` linking the project issue
- [ ] Instructor added as reviewer (`gh pr edit --add-reviewer momokrunic`)

---

## Part 6: Bonus — Story Orchestrator Agent

> **Optional.** This bonus does not replace any Part 1–5 requirement. Do it
> only after the kata is functional and at least one story is implemented
> with the TDD/BDD agent.

Build an agent that drives the TDD/BDD agent story by story. The orchestrator
does not write application code itself. It selects the next user story, hands
it to the TDD/BDD agent, waits for every scenario of that story to be GREEN,
updates the inventory, and repeats until no stories remain.

### Step 1: Build the Orchestrator

- [ ] Agent config created at `.kiro/agents/story-orchestrator.json` (Kiro) or `.opencode/agents/story-orchestrator.md` (OpenCode)
- [ ] Orchestrator reads `docs/user-stories/README.md` and builds the ordered story queue
- [ ] Queue excludes stories marked complete and keeps the priority order from the inventory
- [ ] Orchestrator selects exactly one story at a time and passes its ID, bundle file and scenarios to the TDD/BDD agent
- [ ] It waits for the TDD/BDD agent to finish all scenarios of that story
- [ ] It verifies the story is GREEN: all tests pass and every scenario has a commit
- [ ] It marks the story complete in `docs/user-stories/README.md`
- [ ] It stops on the first failing scenario and reports it instead of skipping to the next story
- [ ] It ends when the queue is empty

### Step 2: Run It End to End

- [ ] Started with at least two unimplemented stories
- [ ] Orchestrator processed them one at a time with no manual copy/paste between agents
- [ ] Every implemented scenario has one commit on GREEN with its Scenario ID
- [ ] `docs/user-stories/README.md` shows the processed stories as complete
- [ ] Final `docker build && docker run` passes
- [ ] Run log or transcript included in the PR

### Step 3: Guardrails

- [ ] Orchestrator never edits application code or tests directly; only the TDD/BDD agent does
- [ ] Orchestrator never commits a RED test
- [ ] Orchestrator asks for approval before starting the next story, or documents an explicit auto-approve policy
- [ ] Dry-run mode lists the queue and the next story without changing files
- [ ] On failure it leaves the repository in a clean, known state and reports the failing Scenario ID

### Step 4: Document the Bonus

- [ ] PR body describes the orchestrator, the story queue and the final outcome
- [ ] Orchestrator config and run log are linked from the PR
