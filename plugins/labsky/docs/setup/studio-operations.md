# Studio Operations

> Reference doc. Read when deciding where a piece of knowledge or work belongs (standard, vault, repo, Claude project), when setting up a new client or project, or when logging work and expenses.

**Status: Proposed.** Practiced since 2026-12-13 in the Entre Bosques project (MINH); the work log lives in that project's files until the Labsky ops CMS exists.

---

## Three layers

| Layer | What it is | Rule |
|---|---|---|
| **Truth** | GitHub repositories | Everything another session, device or person needs lives here |
| **Work** | Claude projects and sessions (web, desktop, mobile, CI) | Workspaces. Never the only copy of a fact, a decision or a record |
| **Record** | The work log in the Labsky ops CMS (Payload) | Every session logs its own work when it finishes a task |

A Claude project's memory and files are isolated: another project, a code session or CI never sees them. What matters beyond one conversation goes to the truth layer in the same turn.

---

## Where each kind of knowledge lives

| Knowledge | Lives in |
|---|---|
| How Labsky writes code, reviews, ships, operates | `labsky-standards` (this repo) |
| A client's brand, voice, content sources, business decisions | `labsky-vault/clients/<client>/` |
| A project's product, audience, copy rules, business decisions | `labsky-vault/clients/<client>/projects/<project>/` |
| The studio itself: philosophy, way of working | `labsky-vault/labsky/` |
| Operational data: work log, expenses, rates, projects and estimates | The Labsky ops CMS (Payload), not a repo |
| A project's stack, commands, technical decisions | The project's repo (`CLAUDE.md`, `docs/decisions/`) |
| Work in progress: conversations, drafts, plans under review | Claude projects |
| A person's own preferences | Their claude.ai account (skills, memory); never project facts |

---

## Claude projects

- **One studio project, "Labsky Studios"**: the standard, the vault, the work log, billing, new clients. Work that spans clients starts here.
- **One project per product** (for MINH: Ciudad Ilamapa, Entre Bosques, Portfolio). Products of the same client relate through `clients/<client>/` in the vault, not through each other's projects.
- A project's instructions stay short: the client id, the vault path, the product repo, and "log your work per `docs/setup/studio-operations.md`". The facts themselves live in the vault.
- Deliverables for the client (plans, briefs, comparisons) may start as Claude Docs; the decision they lead to is recorded with `/labsky:decide`.

### Skills: where each kind goes

| Skill is about | Lives in | Why |
|---|---|---|
| Code, review, shipping | This plugin (`plugins/labsky/skills/`) | Loads in every Labsky repo, on any device and in CI |
| Studio work outside code (work log, billing, briefs) | The owner's claude.ai account skills | Loads in Claude projects, which do not load plugins |

Never leave a skill only in `~/.claude/` on one machine: it does not reach other devices, the cloud or CI.

---

## Devices

Everything in the truth layer and every claude.ai skill or project is reachable from web, desktop and the mobile app. Code sessions on mobile run in the cloud against the GitHub repos and load this plugin from the repo's `.claude/settings.json`. Only `~/.claude/` (auto memory, local settings, local skills) stays on one machine.

---

## Work log

Every session logs its own work when it finishes a task (a deliverable, a requested change, a review), in the same turn. Nobody updates the log by hand.

- **Where**: the Labsky ops CMS, an internal Payload 3 on Cloudflare (same stack as client projects), collections `registro` and `gastos`. Sessions write through its API with a write-only key; people review and correct entries in its admin panel. Code work links to its PR instead of repeating it.
- **Entry fields**: `fecha`, `proyecto` (id from `labsky/proyectos.json`), `fase`, `categoria`, `descripcion`, `horas`, `facturable`, `origen` (`Claude`, or the person), `entregable` (link), `sesion` (link).
- **Hours** are equivalent professional hours: what the task would take Labsky, not the agent's wall-clock time. Round to 0.25 h. Entries with `origen: Claude` are reviewed before billing.
- **Not billable** (`facturable: false`): Labsky's own tooling and fixes to its own mistakes.
- **Projects, phases, categories, rates and estimates** are CMS collections; a new project is added there before its first entry.
- **Report**: the panel shows estimated vs. actual hours and amounts per project live; an export per project and date range produces the spreadsheet for billing. The spreadsheet is generated, never edited.
- At each phase's close, compare actual against estimated hours and report the deviation to the client with the phase approval.
