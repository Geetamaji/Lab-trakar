# AI Agent Instructions for Lab-trakar

## Repository state (scan + preservation)
- Before any scaffold or code generation, the agent MUST perform an automated repository scan:
	- List all files and directories, noting any non-README files, hidden files, and existing manifests.
	- Record findings in /agent-scan/report.txt.
- Preservation rule: do not modify or overwrite any existing non-README file without explicit permission.
	- If any non-README files are present, the agent will:
		- Create a copy snapshot under /agent-scan/preserved/ (preserve original tree structure), or
		- If copy is not possible, stop and ask for explicit permission to proceed.
- If the repo is empty or contains only README.md, the agent may proceed with scaffold creation per the decision order below.

## Error handling for existing files and scaffold placement
- Do not overwrite existing files (other than README updates that include an appended "Scaffold created" note).
- Default scaffold behavior:
	- Create all generated scaffold files under a top-level /scaffold/ directory.
	- If the user grants permission, offer to move scaffold into root or integrate files; otherwise leave in /scaffold/.
- If name collisions occur inside /scaffold/, fail with a clear error message listing collisions and suggested rename options.
- If repository contains tracked files preventing safe snapshotting, stop and ask the user for one of:
	- Grant permission to create scaffold alongside files in /scaffold/.
	- Grant permission to merge specific generated files into existing files (agent will present a 3-way merge plan).
	- Cancel scaffold.

## Clarifying questions — fixed-choice prompts
When asking the user for setup choices, present the exact lists below (agent should require one selection for each category, or explicitly state "Other" and request details).

- Project type (choose one):
	- Library / Package
	- Command-line tool (CLI)
	- Web application (server + client)
	- Backend API / service
	- Data processing / ETL
	- Script / utility
	- Other — require specification

- Language + minimal version (choose one, include exact version):
	- Node.js: 18.x / 20.x / specify
	- Python: 3.10 / 3.11 / specify
	- Go: 1.20 / 1.21 / specify
	- Java: 17 / 21 / specify
	- Rust: 1.70 / 1.71 / specify
	- Other — specify name + version

- Framework / runtime (choose one or None):
	- Node: Express, Fastify, Next.js (specify version)
	- Python: Flask, FastAPI, Django (specify version)
	- Frontend: React, Vue, Svelte (specify version)
	- None / custom runtime
	- Other — specify

- Architecture style (choose one):
	- Monolith
	- Microservice(s)
	- Library-only
	- Serverless
	- Single-page app (SPA) + API
	- Other — specify

- Explicit requirements (select all that apply, then provide details):
	- CI/CD required (GitHub Actions, GitLab CI, other)
	- Containerization required (Dockerfile, docker-compose)
	- Licensing constraints (specify license)
	- Testing coverage target (e.g., unit tests only)
	- Code style/linting (e.g., ESLint, Black)
	- Packaging/publish target (npm, PyPI, Docker image)
	- No external network access during build (air-gapped)
	- Other — specify

## Resolving conflicting/incompatible requirements
- If two or more requirements conflict, the agent will:
	1. Summarize the specific incompatibility in one sentence (e.g., "Requested Node.js 14 but framework Next.js version requires Node.js >=18").
	2. Offer two concrete alternatives (pick one):
		 - Alternative A: Change a requirement to match the ecosystem (explicit change and implications).
		 - Alternative B: Use an isolated scaffold (containerized or separate repo) that supports the conflicting requirement without changing the existing stack.
- The agent will present both alternatives with pros/cons and must wait for user selection before proceeding.

## Preferred build / test workflow question options
Ask the user to pick one of the following workflows (agent must record selection):
- Local dev (developer runs `npm install` / `pip install -r requirements.txt` and `npm test` / `pytest`)
- Containerized dev (provide `Dockerfile` + `docker-compose` and `Makefile` targets)
- CI-first (generate GitHub Actions workflow and test matrix)
- Monorepo tooling (pnpm/workspaces, tox, or similar)
- Minimal (single-step run via `python main.py` or `node index.js`)
- Other — require details

## Decision order: three-step rule for clarifying vs scaffolding
When a scaffold request is received, follow this rule:
1. Scan: Run repository-scan (see above) and detect blocking existing files or conflicts.
2. Clarify: Ask all "required" clarifying questions (choices above) if any are missing or if scan found conflicts/incompatibilities.
3. Scaffold: Only proceed to scaffold when (a) scan shows no blocking files OR user grants explicit permission to preserve/merge, AND (b) required clarifying answers are provided, OR (c) the user requested "scaffold now with safe defaults".
- If user requests immediate scaffold with "safe defaults", the agent will still place generated files under /scaffold/ and create a clear NOTE in /scaffold/README.md describing defaults used.

## Edge cases and scope
- This document covers common scaffold and agent workflows; for edge cases apply these explicit rules to avoid inconsistent behavior:
	- Large repositories (e.g., >1000 files): do not attempt a full snapshot. List top-level and relevant manifest files, record them in `/agent-scan/report.txt`, and ask the user whether to proceed with a targeted scan or a shallow snapshot.
	- Private registries or air-gapped builds: do not attempt network fetches. Ask the user to provide credentials, offline artifacts, or an alternative workflow before generating scaffolds that require external packages.
	- Unknown or unsupported languages: report "unsupported stack" with suggested alternatives and request confirmation before scaffolding.
	- Conflicting requirements: follow the "Resolving conflicting/incompatible requirements" section and do not proceed until the user selects an alternative.
	- Permission and CI concerns: if a requested CI or publish step requires secrets or credentials, do not store secrets in the repo; request secure input and document how to inject them in CI instead.
	- Non-response or ambiguous answers: follow the "Non-response / timeout behavior" section; present a single concrete minimal scaffold plan and require explicit confirmation before any root-level changes.
- Record any deviation from these rules in `/agent-scan/actions.log` with a short justification.

## Non-response / timeout behavior
- If the agent asks clarifying questions and receives no response:
	- After 72 hours (or a configurable timeout), the agent will not commit any scaffold to the repository root.
	- Default fallback: create a fully-contained minimal scaffold in /scaffold/ using the following safe defaults: Node.js 20, minimal HTTP server, single test, GitHub Actions for CI. The agent will open a draft PR (if repo connected to GitHub) or create /scaffold/ and add /scaffold/README.md describing choices and next steps.
	- The agent will log the action in /agent-scan/actions.log with timestamp and chosen defaults.

## Definition: "minimal" scaffold
"Minimal" scaffold means the smallest runnable project that demonstrates the requested stack:
- One runnable entrypoint file (e.g., `src/index.js`, `main.py`, `cmd/myapp.go`) that starts the app or demonstrates the library usage.
- One automated test file that runs via the chosen test runner and passes (example asserts basic behavior).
- One manifest file (one of: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, or a `Makefile` that documents how to run/test).
- A /scaffold/README.md describing how to run and test the minimal scaffold.
- Optionally: a single CI workflow that runs the test.

## Behavior for invalid / incompatible stacks
- If the requested stack is invalid (unknown language, missing versions) or incompatible (framework requires newer runtime), the agent will:
	- Produce a short failure message listing the exact incompatibility(s).
	- Propose up to two actionable remediation options (upgrade runtime / choose alternate framework / containerize).
	- If remediation requires user approval, pause and wait; do not scaffold further.

## Interaction & deliverables
- Always show the planned changes before writing files (diff-like summary).
- Create scaffolds under /scaffold/ by default; only modify root files after explicit permission.
- Produce a short /agent-scan/report.txt and /agent-scan/actions.log for each run.
- When appropriate, open a draft PR with generated files and a clear description of what was done, the defaults used, and what needs user confirmation.

## Useful guidance (concise)
- Link to existing docs rather than duplicating them; currently there are no other docs beyond README.md.
- Keep scaffolds minimal and focused; avoid overengineering before requirements are settled.
- Prefer user confirmation for license, CI, and publish targets.
