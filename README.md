<div align="center">

# Mobius

### An AgenticOS that grows with you.

Not an assistant. A self-evolving production system.

[Website](https://mobius.nutshellai.cn/) · [Documentation](#documentation) · [License](#license)

</div>

<br/>

---

Mobius is an enterprise-grade AgenticOS for real project collaboration. It puts projects, tasks, execution sessions, context, and run history into a single workstation—so agents don't just answer questions, they enter code and business environments to ship, verify, deliver, and iterate.

Most agents stop at the conversation. Mobius reabsorbs code, knowledge, Memory, Skill, Extension, and research outcomes back into system capability. It builds products for you, and uses those products to rebuild itself.

> A ship of Theseus that continuously reshapes itself around your needs.

---

## Table of Contents

1. [What you can do](#what-you-can-do)
2. [Capabilities](#capabilities)
3. [Working Model](#working-model)
4. [Assistant](#assistant)
5. [Quickstart](#quickstart)
6. [Developer Guide](#developer-guide)
7. [Roadmap](#roadmap)
8. [License](#license)

---

## What you can do

**One-person company / solo developer productivity.**
Run multiple parallel lines of work. Receive requirements through the assistant in natural language; let it decompose them into projects and tasks. Multiple Agent Sessions execute in isolated workspaces—you only confirm at key milestones.

**Fast product development with full UI.**
Go from a requirement to a runnable product entirely in the Web UI. Bundled examples—PPT generator, finance news wall, JSON visualizer, 3D physics simulation—serve as starting points for further development.

**Multi-agent research collaboration.**
Spin up an agent team: a Chief Researcher plans, multiple assistants execute sub-topics in parallel, share findings asynchronously through a shared blackboard, and aggregate results into a visual research graph.

---

## Capabilities

Seven capabilities along the same production loop.

### 01. Always-On
Long-horizon operation is not stretching a single conversation longer; it is letting agents truly enter a project and keep working, verifying, and delivering over weeks.

### 02. Self-Evolving
Three concrete layers: user-driven, information-driven, and cognitive-driven improvement. Mobius itself lives as a normal project (`imac-self-develop`); platform improvements go through the same Issue / Session flow.

### 03. Team Workflow
Context auto-injection, structured handoff, parallel isolation, permission and audit. Your team can focus on direction, decisions, and acceptance—agents already understand project state when they take over.

### 04. Multi-Agent
Organize agents with division of labor, alignment, and handoff. Backed by tmux-based Agent runtime hosting Codex / Claude Code. Includes a "whipping" mechanism to detect stalled or underperforming agents.

### 05. Compute Fleet
Manage remote compute nodes (aimux), probe hardware specs, and dispatch work across a fleet. Suitable for large-scale data processing, mass document indexing, simulation, and parallel R&D.

### 06. Human-Friendly
The assistant understands the current page, Project, Issue, and Session. For ambiguous requests, it proposes candidates before guessing. Web, desktop, and mobile converge on the same simple surface.

### 07. Product Incubation
Outputs are real assets: pages, tools, automated apps, research graphs, Skills, Memories, Extensions. Independent front-ends, isolated back-ends, unified governance.

---

## Working Model

The base structure is `Project → Issue → Session`.

- **Project** — Workspace and long-term context container. Binds to a code directory; carries project-level Memory, Skill, Research settings, and context whitelist.
- **Issue** — Clear task unit. Describes goal, scope, constraints, and acceptance criteria.
- **Session** — One real agent execution. Pins model, language, context snapshot, initial instructions, run logs, and final result.

Creating a Session freezes the current Issue, project context, Skill, and Memory into a snapshot. Later changes to global config do not drift an existing Session's context.

### Memory · Skill · Research · Extension

- **Memory** — High-frequency, environment-specific, private or volatile info.
- **Skill** — Stable, reusable agent craft.
- **Research** — Parallel to Issue. Multi-stage investigation, research graphs, Chief Researcher / Assistant roles.
- **Extension** — Apps in `mobius/extension/<name>/`. Unified proxy via `/ext`, isolated execution.

---

## Assistant

XiaoMo is a global floating assistant. Not a Project or Issue—each user has one persistent user-level Agent Session.

- Understands the current route, Project, Issue, Session, and visible page contents.
- Searches user-visible Projects and Issues.
- Creates Project / Issue / Session when information is sufficient.
- Proposes 2–4 clickable candidates instead of guessing on ambiguous requests.
- "Self-shaping" mode: creates improvement Issues inside the self-evolution project.

Boundary: it can create a Session, but will not auto-start a business Agent. The user must confirm execution.

---

## Quickstart

### Option A. Container (recommended)

```bash
git clone https://github.com/nutshellai-tech/mobius.git
cd mobius

docker build -t imac-mobius-base:latest -f deploy/Dockerfile .
docker build -t imac-mobius-exe:latest .

docker compose up
```

### Option B. Local development

Requires `tmux`, Node.js `18+`, Python 3, and at least one Agent CLI (Codex or Claude Code).

```bash
git clone https://github.com/nutshellai-tech/mobius.git
cd mobius
cp .env.example .env
```

Bootstrap the admin user (once):

```bash
cd mobius
IMAC_BOOTSTRAP_USERS="admin:your-password:admin:Administrator" \
  DB_PATH=<data>/mobius.db \
  WORKSPACE_ROOT=<data>/workspace \
  node scripts/bootstrap-users.js
```

Launch:

```bash
cd ..
python3 start.py --detach
```

| Service | URL |
|---|---|
| Frontend | `http://localhost:45616` |
| Backend | `http://localhost:45614` |
| aimux | `http://localhost:45615` |
| VS Code Web | `http://localhost:45617` |

---

## Developer Guide

### Configuration

| Variable | Purpose |
|---|---|
| `ANTHROPIC_AUTH_TOKEN` | Claude Code Agent Session driver |
| `ANTHROPIC_BASE_URL` | Agent API endpoint |
| `ASSISTANT_API_KEY` | Assistant chat model key |
| `ASSISTANT_API_BASE` | Assistant chat endpoint |
| `ASSISTANT_MODEL` | Assistant model |
| `JWT_SECRET` | JWT signing secret |
| `APP_DIR` / `DB_PATH` / `WORKSPACE_ROOT` | Local code, DB, workspace paths |

Generate a `JWT_SECRET`:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Project Structure

```
mobius/
├── mobius/
│   ├── backend/         # API, Agent runtime, routes, services
│   ├── extension/       # Mobius extension apps
│   ├── frontend/        # React / Vite web frontend
│   ├── scripts/         # Bootstrap and maintenance scripts
│   ├── tests/           # Backend and agent tests
│   └── server.js        # Backend entry
├── deploy/              # Podman / Compose deployment
├── docs/                # Design, endpoint, path, ops docs
├── scripts/             # code-server and migration scripts
└── start.py             # Local dev launcher
```

### Code Navigation

| Area | Entry |
|---|---|
| Assistant front-end | `mobius/frontend/src/components/assistant-chat.tsx` |
| Assistant back-end | `mobius/backend/routes/assistant.js` |
| Tour controller | `mobius/frontend/src/components/tour-controller.tsx` |
| Tour logic | `mobius/frontend/src/services/tour.ts` |
| Project / Issue / Session form prefill | `mobius/frontend/src/components/modals.tsx` |
| Session advance guide | `mobius/frontend/src/pages/IssuePage.tsx` |

### Documentation

- [API Key Setup](docs/zhipu-key-setup.md)
- [Path Configuration](docs/path.md)
- [Extension Design](docs/design-ext.md)
- [Endpoint Reference](docs/endpoint.md)
- [Deployment Notes](deploy/README.md)

### Deployment

```bash
git clone -b agent_smart_dev <repo-url> imac
cd imac
cp .env.default deploy/.env
cd deploy
podman compose build
podman compose up
```

Updates:

```bash
cd imac && git pull && cp .env.default deploy/.env
cd deploy && podman compose build && podman compose down && podman compose up
```

---

## Roadmap

As of 2026-06-08, the existing README covered only early bootstrap, the whipping mechanism, Memory/Skill, and deployment. Recent implementation has added:

- XiaoMo upgraded to a persistent user-level Agent Session with configurable model, Skill, Memory.
- XiaoMo front-end sends current page state; back-end handles search / create / clarify via tool calls.
- XiaoMo supports a "self-shaping" entry that creates Issues in the self-evolution project.
- Tour system expanded from a single birthday Demo into three routes with state models, event listeners, and segmented logic.
- Tour system supports cross-route segmentation, form prefill, context snapshot explanation, Session completion advance, and demo project cleanup.
- Only the birthday Demo is wired to first-login auto-trigger; the other two routes still need explicit UI entry points.
- Research, extension projects, and special apps also need to be reflected in the project overview.

---

## License

Mobius uses a custom Source-Available license. Source code may be used for learning, research, education, personal projects, and internal evaluation; any commercial use requires separate authorization. See [LICENSE](LICENSE).

Commercial licensing: `business@nutshellai.cn`

---

<div align="center">

What you see is what you get. What you imagine can grow.

[mobius.nutshellai.cn](https://mobius.nutshellai.cn/)

</div>
