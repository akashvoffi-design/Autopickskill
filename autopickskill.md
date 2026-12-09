<div align="center">

<img src="./assets/autopickskill-banner.png" alt="autopickskill — Token-Aware Skill Router & Auto-Workflow Runner" width="100%" />

# ⚡ `autopickskill` — Token-Aware Skill Router & Auto-Workflow Runner

**Automatically discover every uploaded skill, measure exact token costs, pick the best non-overlapping workflow within your context budget, read their `SKILL.md` files, and execute them on your project.**

![Version](https://img.shields.io/badge/Version-1.0.0-4F46E5?style=for-the-badge)
![Runtime](https://img.shields.io/badge/Antigravity-Global_%26_Workspace-0D9488?style=for-the-badge)
![Dependency](https://img.shields.io/badge/Python-3.8%2B_Zero_Deps-D97706?style=for-the-badge)
![Scope](https://img.shields.io/badge/Skills_Scanned-Workspace_%7C_Global_%7C_Plugins-0F172A?style=for-the-badge)

</div>

---

## 🧭 Table of Contents

1. [Why `autopickskill` Exists](#-why-autopickskill-exists)
2. [Visual System Architecture](#-visual-system-architecture)
3. [How It Works Under the Hood (5-Step Loop)](#-how-it-works-under-the-hood-5-step-loop)
4. [Token Budget & Scoring UI Breakdown](#-token-budget--scoring-ui-breakdown)
5. [Overlap Resolution Matrix](#-overlap-resolution-matrix)
6. [Installation Guide for Any User (Windows, macOS & Linux)](#-installation-guide-for-any-user-windows-macos--linux)
7. [Usage & CLI Reference](#-usage--cli-reference)
8. [Live Output Previews](#-live-output-previews)

---

## 🎯 Why `autopickskill` Exists

When you install multiple skill packs and plugins in Antigravity (`agent-skills`, `superpowers`, `ecc`, `/bughunter`, `/design`, `/ui-ux-pro-max`, `/markitdown`, etc.), your library quickly grows to **190+ skills (~533,000+ tokens)**. Three problems happen immediately:

| ❌ Without `autopickskill` | ✅ With `autopickskill` |
| :--- | :--- |
| **Hidden Skills:** Antigravity's system prompt truncates skills past the context budget limit. | **100% Full Scan:** Reads every `SKILL.md` across workspace, global, and plugin folders on disk. |
| **Blind Token Cost:** You don't know if a skill costs `428` tokens (`slides`) or `5,500+` tokens. | **Token-Budgeted Picks:** Calculates `MetaTok` + `BodyTok` (`~chars / 4`) and enforces a `--budget`. |
| **Duplicate / Conflicting Picks:** Agents guess or load overlapping TDD, review, or UI skills at once. | **Phase-Ordered Routing:** Picks 1–2 top skills per SDLC phase, reads their `SKILL.md`, and executes them in order. |

> [!TIP]
> **`autopickskill` acts as a smart traffic controller.** Instead of dumping half a million tokens of skill manuals into your chat, it inspects your project, picks the leanest high-signal skills (`~6k–16k` tokens), reads them automatically, and drives the work through to completion.

---

## 🏗️ Visual System Architecture

### 1. End-to-End Execution Pipeline

```mermaid
flowchart LR
    U["🧑 User Prompt + Project Folder"] --> S1["1️⃣ Scan Skill Roots<br/>Workspace · Global · Plugins"]
    S1 --> T["2️⃣ Count Tokens<br/>MetaTok + BodyTok (~chars/4)"]
    U --> D["3️⃣ Detect Project Signals<br/>package.json · pyproject.toml · Cargo.toml"]
    T --> SC["4️⃣ Score & Classify Phases<br/>Direct + Synonyms + Stack Signals"]
    D --> SC
    SC --> RR["5️⃣ Round-Robin Budgeter<br/>Cap ≤ --budget (default 16k tok)"]
    RR --> RD["6️⃣ Auto-Read Selected SKILL.md<br/>Parallel read_file Calls"]
    RD --> EX["7️⃣ Execute Workflow on Project<br/>Phase 1 → 2 → 3 → 4 → 5 + Verify"]

    style U fill:#0F172A,color:#F8FAFC,stroke:#334155
    style SC fill:#4F46E5,color:#FFFFFF,stroke:#3730A3
    style RR fill:#0D9488,color:#FFFFFF,stroke:#115E59
    style EX fill:#D97706,color:#FFFFFF,stroke:#92400E
```

### 2. Agent Runtime Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent as Antigravity Agent
    participant Script as list_skills_tokens.py
    participant Disk as Installed SKILL.md Files
    participant Repo as Active Project

    User->>Agent: /autopickskill "Build Next.js dashboard + secure API + tests"
    Agent->>Script: Run --project "." --plan "<task>" --budget 16000
    Script->>Disk: Walk workspace, ~/.gemini/config/skills & plugins
    Script->>Repo: Detect stack markers (package.json, tsconfig, etc.)
    Script-->>Agent: Ranked phase plan + token costs + exact SKILL.md paths
    Agent->>Disk: Auto-read every picked SKILL.md (in parallel)
    loop Phases 1 → 5
        Agent->>Repo: Apply phase rules, scripts & checklists
        Agent->>Repo: Run tests / build / verification
    end
    Agent-->>User: Report skills picked, tokens used & verified results
```

### 3. Discovery Priority Order (Highest → Lowest)

```mermaid
flowchart TD
    W["1. Workspace Skills<br/>.agents/skills/*/SKILL.md (Priority +1.2)"] --> G["2. Global Skills<br/>~/.gemini/config/skills/*/SKILL.md (Priority +0.8)"]
    G --> P["3. Plugin Skills<br/>~/.gemini/config/plugins/*/skills/*/SKILL.md (Priority +0.4)"]
    P --> B["4. Built-in Skills (Optional)<br/>~/.gemini/antigravity/builtin/skills/*/SKILL.md (+0.0)"]

    style W fill:#ECFDF5,stroke:#059669,color:#064E3B
    style G fill:#EEF2FF,stroke:#4F46E5,color:#1E1B4B
    style P fill:#FFFBEB,stroke:#D97706,color:#78350F
    style B fill:#F8FAFC,stroke:#64748B,color:#1E293B
```

---

## ⚙️ How It Works Under the Hood (5-Step Loop)

### Step 1 — Full Inventory & Token Counting
`list_skills_tokens.py` scans all discovery roots on disk (never relying solely on the truncated `<skills>` prompt list). For every `SKILL.md`, it splits YAML frontmatter from the Markdown body and computes:

- **`MetaTok`**: `ceil(len(frontmatter) / 4)` — cost of the skill's name & trigger metadata.
- **`BodyTok`**: `ceil(len(body) / 4)` — cost of loading the full instructions into context.
- **`Total`**: `MetaTok + BodyTok` — total token budget required to activate and read the skill.

### Step 2 — Project Stack Detection
It inspects the target project directory for technology markers (`package.json`, `next.config.*`, `tsconfig.json`, `vite.config.*`, `tailwind.config.*`, `pyproject.toml`, `manage.py`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle`, `composer.json`, `Gemfile`, `pubspec.yaml`, `Dockerfile`) and `package.json` dependencies (`next`, `react`, `vue`, `nuxt`, `angular`, `tailwind`, `shadcn`, `prisma`, `vitest`, `playwright`, `express`, `nestjs`).

### Step 3 — Phase Classification & Scoring
Every skill is assigned to one of **5 ordered SDLC workflow phases** and scored against your prompt:

| Phase | Purpose | Example Skills Matched |
| :--- | :--- | :--- |
| **`1-discover-plan`** | Brainstorming, specs, constraints, planning | `brainstorming`, `spec-driven-development`, `writing-plans`, `intent-driven-development` |
| **`2-design-ui`** | UI/UX intelligence, design tokens, branding, slides | `ui-ux-pro-max`, `ui-styling`, `design`, `design-system`, `banner-design`, `slides` |
| **`3-implement-stack`** | Architecture, APIs, database, framework patterns | `api-and-interface-design`, `nextjs-turbopack`, `fastapi-patterns`, `postgres-patterns` |
| **`4-test-debug-security`** | TDD, E2E, debugging, security, reverse-eng, QA | `bughunter`, `craft-anything`, `e2e-testing`, `systematic-debugging`, `verification-loop` |
| **`5-ship-docs-memory`** | Git finish, CI/CD, ADRs, docs, Markdown conversion | `finishing-a-development-branch`, `shipping-and-launch`, `documentation-and-adrs`, `markitdown` |

**Relevance Scoring Formula:**
- **Direct query word in skill name:** `+8.0` (or `+5.0` substring ≥4 chars) · **in description:** `+3.0` (`+2.0` prefix)
- **Expanded synonym in skill name:** `+3.5` (`+2.5` substring) · **in description:** `+1.5`
- **Detected project signal in name:** `+3.5` · **in description:** `+1.5`
- **Scope priority bonus:** `workspace (+1.2)` > `global (+0.8)` > `plugin (+0.4)` > `builtin (+0.0)`
- **Noise gate:** Skills scoring `< 4.0` are filtered out automatically.

### Step 4 — Round-Robin Budget Allocation & Auto-Read
Instead of letting Phase 1 or Phase 2 eat the entire token budget, `autopickskill` picks **slot 1 across all active phases first**, then **slot 2**, capping total loaded skill tokens under `--budget` (default `16,000`). The agent then calls `read_file` in parallel on **every picked `SKILL.md`** before touching code.

### Step 5 — Phase-by-Phase Execution
The agent follows each loaded skill's checklist, helper scripts, and verification gates directly inside your project and summarizes:
1. Total skills scanned & selected token budget used
2. The exact workflow applied (`Phase → Skill → Action`)
3. Verified file changes and test/build outputs.

---

## 📊 Token Budget & Scoring UI Breakdown

Visual representation of how `autopickskill` budgets context on a real full-stack request (`--budget 16000`):

```text
╭──────────────────────────────────────────────────────────────────────────────────────────╮
│ ⚡ AUTOPICKSKILL — WORKFLOW ROUTER & TOKEN BUDGET MONITOR                                │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ Project   : C:\Users\...\my-project                                                      │
│ Library   : 190 Installed Skills (~533,430 total tokens)                                 │
│ Budget    : [███████████████████████░░░]  14,744 / 16,000 tokens (92.1% utilized)        │
├───────────────────────┬──────────────────────────┬──────────────┬────────┬───────────────┤
│ PHASE                 │ AUTO-PICKED SKILL        │ SOURCE       │ TOKENS │ RELEVANCE     │
├───────────────────────┼──────────────────────────┼──────────────┼────────┼───────────────┤
│ 2-design-ui           │ ui-styling               │ global       │  2,734 │ █████░ 14.3   │
│ 2-design-ui           │ ui-ux-pro-max            │ global       │  4,516 │ ████░░ 10.8   │
│ 3-implement-stack     │ api-and-interface-design │ agent-skills │  3,713 │ ██████ 15.9   │
│ 3-implement-stack     │ nextjs-turbopack         │ ecc          │    782 │ ███░░░  8.4   │
│ 4-test-debug-security │ e2e-testing              │ ecc          │  2,009 │ █████░ 13.4   │
│ 4-test-debug-security │ verification-loop        │ ecc          │    990 │ ████░░  9.9   │
╰───────────────────────┴──────────────────────────┴──────────────┴────────┴───────────────╯
```

---

## 🔀 Overlap Resolution Matrix

When multiple uploaded plugins offer similar skills, `autopickskill` enforces a single clean winner per role:

| Overlapping Domain | Default Primary Pick | Switch To Alternative When... |
| :--- | :--- | :--- |
| **Planning & Specs** | `superpowers/writing-plans` or `agent-skills/spec-driven-development` | Use `ecc/intent-driven-development` when product scope is ambiguous |
| **TDD Workflow** | `superpowers/test-driven-development` | Use `ecc/*-tdd` for framework-specific stacks (`django`, `springboot`, `laravel`, `quarkus`) |
| **UI & Design** | `/ui-ux-pro-max` + `/ui-styling` (web app UI) or `/design` (brand/logo/slides) | Add `/design-system` when compiling JSON/CSS design tokens |
| **Debugging** | `superpowers/systematic-debugging` | Use `agent-skills/browser-testing-with-devtools` for live browser/DOM issues |
| **Security & Reverse Eng.** | `/bughunter` (source/API/web security) · `/craft-anything` (binaries/APKs/Electron) | Use `ecc/leanrea` for offline CLI inspection without MCP |
| **Final Verification** | `ecc/verification-loop` or `superpowers/verification-before-completion` | Use `ecc/production-audit` right before a production deployment |

---

## 💻 Installation Guide for Any User (Windows, macOS & Linux)

Share this guide with any teammate or new computer to install `autopickskill` in **under 2 minutes**.

### Prerequisites
- **Antigravity** installed on the machine.
- **Python 3.8+** available in your terminal (`python --version` on Windows, `python3 --version` on macOS/Linux). *Zero third-party pip packages are required.*

### Option A — Global Install (Recommended: Works Across All Projects)

#### 1. Create the skill folder structure
```text
~/.gemini/config/skills/autopickskill/
├── SKILL.md
└── scripts/
    └── list_skills_tokens.py
```

**On Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\autopickskill\scripts"
```

**On macOS / Linux (Bash/Zsh):**
```bash
mkdir -p ~/.gemini/config/skills/autopickskill/scripts
```

#### 2. Add the two skill files (`SKILL.md` and `scripts/list_skills_tokens.py`)

- **From this machine:** Copy `C:\Users\...\.gemini\config\skills\autopickskill\` into the new computer's `~/.gemini/config/skills/autopickskill/`.
- **From scratch on a new computer:** Save the exact `SKILL.md` and `scripts/list_skills_tokens.py` files from the collapsible **Turnkey Source Files** section at the bottom of this guide.

#### Option B — Workspace / Team Install (Share via Git)
Place the exact same `autopickskill/` folder inside any repository:
```text
<your-repo>/.agents/skills/autopickskill/
├── SKILL.md
└── scripts/
    └── list_skills_tokens.py
```
Commit `.agents/skills/autopickskill/` to Git — anyone who clones the repo gets `autopickskill` automatically at highest priority (`workspace > global`)!

> [!IMPORTANT]
> **Cross-Platform Note for macOS/Linux Users:** Inside `SKILL.md`, commands default to `python "C:\Users\..."` for Windows. On macOS or Linux, update the path in `SKILL.md` to `python3 "$HOME/.gemini/config/skills/autopickskill/scripts/list_skills_tokens.py"` (or use relative `.agents/skills/autopickskill/scripts/list_skills_tokens.py` for workspace installs).

#### 3. Verify Installation

Run the scanner in your terminal:

**Windows (PowerShell):**
```powershell
python "$env:USERPROFILE\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py" --match "autopickskill"
```

**macOS / Linux:**
```bash
python3 ~/.gemini/config/skills/autopickskill/scripts/list_skills_tokens.py --match "autopickskill"
```

**Expected Verification Output:**
```text
Skills Found: 1 | Metadata Tokens: ~100 | Full Body+Meta Tokens: ~1,615

Scope      Source        Skill                            MetaTok  BodyTok   Total  Phase
---------------------------------------------------------------------------------------------------------
global     global        autopickskill                        100     1515    1615  3-implement-stack
```

#### 4. Start Using in Antigravity
Open a new chat (or refresh skills) and type:
- `/autopickskill` followed by your project task, e.g.:
  `/autopickskill Build a FastAPI auth endpoint with Postgres and pytest tests`
- Or ask directly in natural language:
  `"List all my uploaded skills with their token counts and auto-pick the best workflow for this repo."`

---

## 🛠️ Usage & CLI Reference

| Command | Purpose |
| :--- | :--- |
| `python list_skills_tokens.py` | Full inventory table of all uploaded skills with `MetaTok`, `BodyTok`, `Total`, and `Phase`. |
| `python list_skills_tokens.py --match "security"` | Filter the skill & token list by keyword or plugin source. |
| `python list_skills_tokens.py --project "." --plan "<task>"` | Auto-detect stack, score skills, and pick a workflow plan within `--budget` (`16000`). |
| `python list_skills_tokens.py --plan "<task>" --budget 12000 --per-phase 1` | Tighter budget mode: max 12k tokens and 1 primary skill per phase. |
| `python list_skills_tokens.py --include-builtin` | Include Antigravity's built-in skills in the scan/plan. |
| `python list_skills_tokens.py --json` | Machine-readable JSON output (`path`, `fm_tokens`, `body_tokens`, `total_tokens`, `phase`, `score`). |

---

## 🧪 Live Output Previews

<details>
<summary><strong>Preview 1: Creative & Presentation Workflow (<code>--plan "create brand logo and presentation slides" --budget 12000</code>)</strong></summary>

```text
Project: C:\Users\...\my-project
Detected Signals: none
Installed Skills: 190 (~533,430 total tokens)
Selected Workflow Budget: 5,467 / 12,000 tokens

Phase                  Skill                          Source         Tokens  Score  Path
----------------------------------------------------------------------------------------------------------------------
2-design-ui            frontend-slides                ecc              1773   14.4  C:\Users\...\.gemini\config\plugins\ecc\skills\frontend-slides\SKILL.md
2-design-ui            design                         global           3694   13.3  C:\Users\...\.gemini\config\skills\design\SKILL.md
```

</details>

<details>
<summary><strong>Preview 2: Security Audit & Bug Hunt Workflow (<code>--plan "audit security vulnerabilities and hunt bugs in API" --budget 12000 --per-phase 1</code>)</strong></summary>

```text
Project: C:\Users\...\my-project
Detected Signals: none
Installed Skills: 190 (~533,430 total tokens)
Selected Workflow Budget: 6,266 / 12,000 tokens

Phase                  Skill                          Source         Tokens  Score  Path
----------------------------------------------------------------------------------------------------------------------
3-implement-stack      api-design                     ecc              3297   15.4  C:\Users\...\.gemini\config\plugins\ecc\skills\api-design\SKILL.md
4-test-debug-security  bughunter                      global           2969   28.8  C:\Users\...\.gemini\config\skills\bughunter\SKILL.md
```

</details>

<details>
<summary><strong>Preview 3: Full-Stack App Workflow (<code>--plan "build a nextjs tailwind dashboard with secure api and tests" --budget 16000</code>)</strong></summary>

```text
Project: C:\Users\...\my-project
Detected Signals: none
Installed Skills: 190 (~533,430 total tokens)
Selected Workflow Budget: 14,744 / 16,000 tokens

Phase                  Skill                          Source         Tokens  Score  Path
----------------------------------------------------------------------------------------------------------------------
2-design-ui            ui-styling                     global           2734   14.3  C:\Users\...\.gemini\config\skills\ui-styling\SKILL.md
2-design-ui            ui-ux-pro-max                  global           4516   10.8  C:\Users\...\.gemini\config\skills\ui-ux-pro-max\SKILL.md
3-implement-stack      api-and-interface-design       agent-skills     3713   15.9  C:\Users\...\.gemini\config\plugins\agent-skills\skills\api-and-interface-design\SKILL.md
3-implement-stack      nextjs-turbopack               ecc               782    8.4  C:\Users\...\.gemini\config\plugins\ecc\skills\nextjs-turbopack\SKILL.md
4-test-debug-security  e2e-testing                    ecc              2009   13.4  C:\Users\...\.gemini\config\plugins\ecc\skills\e2e-testing\SKILL.md
4-test-debug-security  verification-loop              ecc               990    9.9  C:\Users\...\.gemini\config\plugins\ecc\skills\verification-loop\SKILL.md
```

</details>

## 📦 Turnkey Source Files (For Fresh Installs on Any Computer)

<details>
<summary><strong>File 1: <code>SKILL.md</code></strong> (save as <code>~/.gemini/config/skills/autopickskill/SKILL.md</code> — replace <code>...</code> with your username on Windows, or update path for macOS/Linux)</summary>

````markdown
---
name: autopickskill
description: >-
  Use when starting a project task, when the user wants a full list of installed
  skills with token counts, or when multiple uploaded skills and plugins must be
  automatically selected, read, and applied in workflow order to complete work
  in a project.
argument-hint: "[task-or-workflow] [--budget 16000] [--list]"
metadata:
  author: user
  version: "1.0.0"
---

# Autopickskill — Token-Aware Skill Inventory & Automatic Workflow Runner

Automatically scans every skill installed across workspace, global, and plugin roots with estimated token counts, selects the best-fit skills for the project's workflow within a token budget, reads their `SKILL.md` files, and applies them end-to-end on the project.

## Script Path

Run the bundled scanner with Python (`python` on Windows, `python3` on macOS/Linux) using its absolute path inside this skill directory:

- Windows: `C:\Users\...\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py`
- Relative to this `SKILL.md`: `scripts/list_skills_tokens.py`

## Mandatory Execution Loop

Follow these five steps in order whenever `/autopickskill` is invoked or auto-activated:

### Step 1: Scan All Installed Skills with Token Counts

Run the scanner against the active project root so hidden/budget-truncated skills in `<skills>` are never missed:

```bash
# List every uploaded skill with MetaTok, BodyTok, Total tokens, and Phase
python "C:\Users\...\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py" --project "<project-root>"

# Or auto-score and pick a token-budgeted workflow plan for the user's task
python "C:\Users\...\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py" --project "<project-root>" --plan "<user task description>" --budget 16000
```

- Token counts are character-based estimates (`ceil(chars / 4)`), separating frontmatter (`MetaTok`) from instructions (`BodyTok`).
- Pass `--include-builtin` if Antigravity's built-in skills should also be considered.
- Pass `--json` when you want structured fields (`path`, `total_tokens`, `phase`, `score`).

### Step 2: Inspect Project & Confirm Workflow Phases

Check the project signals printed by the script (or inspect `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, directory layout) and organize the task into active phases:

1. `1-discover-plan` — clarify requirements, brainstorm, spec, or plan
2. `2-design-ui` — brand, design tokens, UI/UX system, styling, banners, slides
3. `3-implement-stack` — stack patterns, API contracts, database, incremental coding
4. `4-test-debug-security` — TDD, debugging, security audit (`bughunter`), binary inspection (`craft-anything`), code review, verification
5. `5-ship-docs-memory` — git branch finish, CI/CD, docs/ADRs, memory handoff, document conversion

Skip phases that do not apply to the user's request (for example, skip `2-design-ui` for a pure backend CLI task).

### Step 3: Auto-Pick Skills & Resolve Overlaps

Keep loaded skill context lean (default `--budget 16000` tokens, `--per-phase 2`). When multiple plugins provide overlapping skills, pick **one** primary skill per role using this precedence:

| Capability Overlap | Default Primary Pick | When to Switch |
|---|---|---|
| Planning & Specs | `superpowers/writing-plans` or `agent-skills/spec-driven-development` | Use `ecc/intent-driven-development` for ambiguous product scope |
| TDD & Coding Loop | `superpowers/test-driven-development` | Use `ecc/*-tdd` when a specific framework (`django`, `springboot`, `laravel`, `quarkus`) is detected |
| UI & Creative | `/ui-ux-pro-max` + `/ui-styling` (code UI) or `/design` (brand/logo/banner/slides) | Add `/design-system` if managing token JSON/CSS files |
| Debugging | `superpowers/systematic-debugging` | Use `agent-skills/browser-testing-with-devtools` for live DOM/console bugs |
| Security & RE | `/bughunter` (code/web security), `/craft-anything` (shipped binaries/APKs/Electron) | Use `ecc/leanrea` when no MCP server is needed |
| Final Verification | `ecc/verification-loop` or `superpowers/verification-before-completion` | Use `ecc/production-audit` before production launch |

### Step 4: Auto-Read Every Picked `SKILL.md`

Before writing project code or executing workflow steps:

1. Call `read_file` on **every** selected skill's `SKILL.md` path returned in Step 1 (batch independent `read_file` calls in parallel).
2. Never guess, invent, or paraphrase instructions from a skill you have not read in the current session.
3. If a picked skill references a `scripts/` helper or `references/` file needed for the current phase, read/run it on demand while staying inside the token budget.

### Step 5: Execute the Workflow Directly on the Project

Drive the project task through each active phase using the loaded skills:

1. Apply each picked skill's rules, scripts, and checklists in phase order (`1 → 2 → 3 → 4 → 5`).
2. Run real verification commands (tests, typecheck, build, lint, or browser checks) required by Phase 4 before finishing.
3. In your final response, report:
   - The **Skills Checked & Token Summary** (total installed skills/tokens + picked skills with their token counts)
   - The **Applied Workflow** (`Phase → Skill → What it did in the project`)
   - **Verified Results** (files changed and command outputs observed).

## CLI Quick Reference

```bash
# 1. Full inventory with token counts (table)
python "C:\Users\...\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py"

# 2. Filter inventory by keyword
python "C:\Users\...\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py" --match "security"

# 3. Auto-pick workflow skills within a 12k token budget (1 skill per phase)
python "C:\Users\...\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py" --project "." --plan "fix auth bug and add pytest tests" --budget 12000 --per-phase 1

# 4. Machine-readable JSON output including built-in skills
python "C:\Users\...\.gemini\config\skills\autopickskill\scripts\list_skills_tokens.py" --plan "create brand slides" --include-builtin --json
```

## Guardrails

- **Never claim a skill was applied if you did not read its `SKILL.md`.**
- **Respect Antigravity scope precedence:** `workspace > global > plugin > builtin`.
- **Keep `--budget` realistic:** Do not dump 500k+ tokens of all `SKILL.md` files into context; always use the scanner to budget and select only the relevant workflow skills.
````

</details>

<details>
<summary><strong>File 2: <code>scripts/list_skills_tokens.py</code></strong> (save as <code>~/.gemini/config/skills/autopickskill/scripts/list_skills_tokens.py</code>)</summary>

```python
#!/usr/bin/env python3
"""Scan installed Antigravity skills, estimate token counts, and auto-pick workflow skills."""

import argparse
import json
import math
import re
from pathlib import Path

PRIORITY_ORDER = {"workspace": 1, "global": 2, "plugin": 3, "builtin": 4}

STOPWORDS = {
    "a", "an", "and", "are", "as", "at", "be", "by", "for", "from", "has",
    "in", "is", "it", "need", "of", "on", "or", "that", "the", "this", "to",
    "use", "user", "with", "work", "working", "project", "build", "create",
    "make", "want", "how", "when", "what", "will", "you", "your",
}

EXACT_PHASE_OVERRIDES = {
    "api-design": "3-implement-stack",
    "api-and-interface-design": "3-implement-stack",
    "loop-design-check": "4-test-debug-security",
    "frontend-design-direction": "2-design-ui",
    "design-system": "2-design-ui",
    "design": "2-design-ui",
    "banner-design": "2-design-ui",
    "ui-ux-pro-max": "2-design-ui",
    "ui-styling": "2-design-ui",
    "brand": "2-design-ui",
    "slides": "2-design-ui",
    "frontend-slides": "2-design-ui",
    "markitdown": "5-ship-docs-memory",
    "bughunter": "4-test-debug-security",
    "craft-anything": "4-test-debug-security",
    "leanrea": "4-test-debug-security",
}

PHASE_RULES = [
    ("1-discover-plan", [
        "brainstorm", "interview", "idea-refine", "spec-driven", "writing-plans",
        "planning", "intent-driven", "product-lens", "constraint-driven", "council",
        "story-lifecycle", "codebase-onboarding", "using-superpowers", "using-agent-skills",
        "ecc-guide", "ecc-recipes",
    ]),
    ("2-design-ui", [
        "ui-ux", "design-system", "banner-design", "brand", "slides", "ui-styling",
        "frontend-design", "make-interfaces-feel-better", "frontend-a11y",
        "accessibility", "motion-", "ui-canvas", "ui-to-vue",
    ]),
    ("4-test-debug-security", [
        "tdd", "test-driven", "testing", "bughunter", "security", "systematic-debugging",
        "debugging", "verification", "santa-method", "doubt-driven", "code-review",
        "requesting-code-review", "receiving-code-review", "browser-qa",
        "browser-testing", "e2e", "production-audit", "performance-optimization",
        "react-performance", "click-path-audit", "code-simplification",
        "codehealth", "craft-anything", "leanrea", "eval-harness", "delivery-gate",
    ]),
    ("5-ship-docs-memory", [
        "shipping-and-launch", "ci-cd", "observability", "finishing-a-development-branch",
        "git-workflow", "conventional-commit", "documentation-and-adrs",
        "architecture-decision-records", "living-docs", "code-tour",
        "unified-memory", "growth-log", "continuous-learning",
        "deprecation-and-migration", "markitdown",
    ]),
    ("3-implement-stack", [
        "incremental-implementation", "subagent-driven", "executing-plans",
        "dispatching-parallel", "using-git-worktrees", "source-driven",
        "api-", "backend-patterns", "frontend-patterns", "-patterns",
        "react-", "nextjs-", "vue-", "nuxt", "angular-", "django-",
        "fastapi-", "springboot-", "quarkus-", "laravel-", "rails-", "postgres-",
        "mysql-", "prisma-", "redis-", "clickhouse-", "mcp-server", "hexagonal",
        "error-handling", "coding-standards", "database-migrations", "bun-runtime",
        "vite-patterns", "i18n-sync",
    ]),
]

STACK_MARKERS = {
    "package.json": ["typescript", "javascript", "node"],
    "next.config": ["nextjs", "react", "frontend"],
    "tsconfig.json": ["typescript"],
    "vite.config": ["vite", "frontend"],
    "tailwind.config": ["tailwind", "ui-styling", "frontend"],
    "pyproject.toml": ["python", "pytest"],
    "requirements.txt": ["python"],
    "manage.py": ["django", "python"],
    "Cargo.toml": ["rust"],
    "go.mod": ["golang"],
    "pom.xml": ["java", "springboot"],
    "build.gradle": ["java", "kotlin", "springboot"],
    "composer.json": ["php", "laravel"],
    "Gemfile": ["rails", "ruby"],
    "pubspec.yaml": ["flutter", "dart"],
    "Dockerfile": ["ci-cd", "production-audit"],
}

QUERY_SYNONYMS = {
    "nextjs": ["react", "frontend"],
    "next": ["nextjs", "react", "frontend"],
    "tailwind": ["ui-styling", "css", "shadcn"],
    "dashboard": ["frontend", "ui", "ux"],
    "ui": ["ux", "frontend", "ui-styling", "ui-ux-pro-max"],
    "ux": ["ui", "ui-ux-pro-max"],
    "api": ["backend", "endpoint", "rest", "api-design"],
    "secure": ["security", "hardening", "bughunter", "auth", "owasp"],
    "security": ["hardening", "bughunter", "audit"],
    "test": ["testing", "tdd", "e2e", "verification"],
    "tests": ["testing", "tdd", "e2e", "verification"],
    "debug": ["debugging", "systematic-debugging"],
    "bug": ["bughunter", "debugging"],
    "pdf": ["markitdown"],
    "markdown": ["markitdown"],
    "logo": ["brand", "cip"],
    "banner": ["banner-design"],
    "slides": ["presentation", "slides"],
}


def estimate_tokens(text: str) -> int:
    return math.ceil(len(text) / 4) if text else 0


def tokenize_words(text: str) -> set[str]:
    return set(re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower()))


def parse_skill_md(path: Path) -> dict:
    raw = path.read_text(encoding="utf-8", errors="replace")
    fm_text = ""
    body_text = raw
    m = re.match(r"^---\s*\n(.*?)\n---\s*\n?(.*)$", raw, re.S)
    if m:
        fm_text = m.group(1)
        body_text = m.group(2)

    name_m = re.search(r"^name:\s*(.+)$", fm_text, re.M)
    name = name_m.group(1).strip().strip("\"'") if name_m else path.parent.name

    desc_m = re.search(r"description:\s*(.+?)(?:\n[a-zA-Z_-]+:|\Z)", fm_text, re.S)
    desc = ""
    if desc_m:
        desc = re.sub(r"\s+", " ", desc_m.group(1)).strip().strip("\"' >-")

    fm_tokens = estimate_tokens(fm_text)
    body_tokens = estimate_tokens(body_text)

    return {
        "name": name,
        "dir_name": path.parent.name,
        "description": desc,
        "path": str(path),
        "fm_tokens": fm_tokens,
        "body_tokens": body_tokens,
        "total_tokens": fm_tokens + body_tokens,
        "words": len(raw.split()),
        "has_scripts": (path.parent / "scripts").is_dir(),
        "has_refs": (path.parent / "references").is_dir(),
    }


def classify_phase(skill_name: str) -> str:
    low = skill_name.lower()
    if low in EXACT_PHASE_OVERRIDES:
        return EXACT_PHASE_OVERRIDES[low]
    for phase, patterns in PHASE_RULES:
        if any(p in low for p in patterns):
            return phase
    return "3-implement-stack"


def find_workspace_roots(project_dir: Path) -> list[Path]:
    roots = []
    cur = project_dir.resolve()
    while True:
        roots.append(cur)
        if (cur / ".git").exists() or cur.parent == cur:
            break
        cur = cur.parent
    return roots


def discover_skills(project_dir: Path, include_builtin: bool = False) -> list[dict]:
    home = Path.home()
    config_root = home / ".gemini" / "config"
    candidates = []

    for ws in find_workspace_roots(project_dir):
        for folder in [".agents/skills", ".agent/skills", "_agents/skills", "_agent/skills"]:
            base = ws / folder
            if base.is_dir():
                for p in sorted(base.glob("*/SKILL.md")):
                    candidates.append(("workspace", "workspace", p))

    global_skills = config_root / "skills"
    if global_skills.is_dir():
        for p in sorted(global_skills.glob("*/SKILL.md")):
            candidates.append(("global", "global", p))

    plugins_dir = config_root / "plugins"
    if plugins_dir.is_dir():
        for plugin in sorted(plugins_dir.iterdir()):
            sk_dir = plugin / "skills"
            if sk_dir.is_dir():
                for p in sorted(sk_dir.glob("*/SKILL.md")):
                    candidates.append(("plugin", plugin.name, p))

    if include_builtin:
        builtin_dir = home / ".gemini" / "antigravity" / "builtin" / "skills"
        if builtin_dir.is_dir():
            for p in sorted(builtin_dir.glob("*/SKILL.md")):
                candidates.append(("builtin", "builtin", p))

    seen_paths = set()
    results = []
    for scope, source, path in candidates:
        resolved = str(path.resolve())
        if resolved in seen_paths:
            continue
        seen_paths.add(resolved)
        info = parse_skill_md(path)
        info["scope"] = scope
        info["source"] = source
        info["phase"] = classify_phase(info["name"])
        info["priority"] = PRIORITY_ORDER[scope]
        results.append(info)
    return results


def detect_project_signals(project_dir: Path) -> list[str]:
    signals = []
    if not project_dir.is_dir():
        return signals
    entries = [p.name for p in project_dir.iterdir()]
    for marker, tags in STACK_MARKERS.items():
        if any(e.startswith(marker) for e in entries):
            signals.extend(tags)
    pkg = project_dir / "package.json"
    if pkg.is_file():
        txt = pkg.read_text(encoding="utf-8", errors="replace").lower()
        for dep in ["next", "react", "vue", "nuxt", "angular", "tailwind", "shadcn", "prisma", "vitest", "playwright", "express", "nestjs"]:
            if dep in txt:
                signals.append(dep)
    return sorted(set(signals))


def expand_terms(raw_terms: list[str]) -> tuple[list[str], list[str]]:
    direct = []
    synonyms = []
    for t in raw_terms:
        if t in STOPWORDS or len(t) < 2:
            continue
        direct.append(t)
        for syn in QUERY_SYNONYMS.get(t, []):
            if syn not in direct:
                synonyms.append(syn)
    return list(dict.fromkeys(direct)), list(dict.fromkeys(synonyms))


def score_skill(skill: dict, direct_terms: list[str], syn_terms: list[str], project_signals: list[str]) -> float:
    if skill["dir_name"].lower() == "autopickskill":
        return -1.0

    name_tokens = set(re.findall(r"[a-z0-9]+", f"{skill['name']} {skill['dir_name']}".lower()))
    name_str = f"{skill['name']} {skill['dir_name']}".lower()
    desc_tokens = tokenize_words(skill["description"])
    desc_str = skill["description"].lower()

    score = 0.0
    for term in direct_terms:
        if term in name_tokens or term == name_str:
            score += 8.0
        elif len(term) >= 4 and term in name_str:
            score += 5.0
        if term in desc_tokens:
            score += 3.0
        elif len(term) >= 4 and re.search(rf"\b{re.escape(term)}", desc_str):
            score += 2.0

    for term in syn_terms:
        if term in name_tokens or term == name_str:
            score += 3.5
        elif len(term) >= 4 and term in name_str:
            score += 2.5
        if term in desc_tokens:
            score += 1.5

    for sig in project_signals:
        if sig in name_tokens or (len(sig) >= 4 and sig in name_str):
            score += 3.5
        elif sig in desc_tokens:
            score += 1.5

    if score <= 0:
        return 0.0

    score += max(0.0, (4 - skill["priority"]) * 0.4)
    return round(score, 2)


def select_workflow_plan(skills: list[dict], query: str, project_dir: Path, budget: int, per_phase: int) -> dict:
    raw_terms = re.findall(r"[a-z0-9_-]+", query.lower())
    direct_terms, syn_terms = expand_terms(raw_terms)
    signals = detect_project_signals(project_dir)

    scored = []
    for sk in skills:
        s = score_skill(sk, direct_terms, syn_terms, signals)
        if s >= 4.0:
            item = dict(sk)
            item["score"] = s
            scored.append(item)

    phases = {}
    for item in scored:
        phases.setdefault(item["phase"], []).append(item)

    for p in phases:
        phases[p].sort(key=lambda x: (-x["score"], x["priority"], x["total_tokens"]))

    selected = []
    used_tokens = 0
    seen_names = set()

    # Round-robin across phases so late phases (testing, security, shipping) are never starved
    for slot in range(per_phase):
        for phase_name in sorted(phases.keys()):
            for c in phases[phase_name]:
                norm_name = c["name"].lower()
                if norm_name in seen_names:
                    continue
                if used_tokens + c["total_tokens"] > budget and selected:
                    continue
                selected.append(c)
                seen_names.add(norm_name)
                used_tokens += c["total_tokens"]
                break

    selected.sort(key=lambda x: (x["phase"], -x["score"]))

    return {
        "project_dir": str(project_dir),
        "project_signals": signals,
        "query": query,
        "token_budget": budget,
        "selected_tokens": used_tokens,
        "total_installed_skills": len(skills),
        "total_installed_tokens": sum(s["total_tokens"] for s in skills),
        "selected": selected,
    }


def main():
    parser = argparse.ArgumentParser(description="List Antigravity skills with token counts and auto-pick workflow skills.")
    parser.add_argument("--project", default=".", help="Project root directory (default: current directory)")
    parser.add_argument("--plan", default="", help="Task/workflow description to auto-pick skills for")
    parser.add_argument("--match", default="", help="Filter skill list by keyword")
    parser.add_argument("--budget", type=int, default=16000, help="Max total tokens of selected SKILL.md files (default: 16000)")
    parser.add_argument("--per-phase", type=int, default=2, help="Max skills to pick per workflow phase (default: 2)")
    parser.add_argument("--include-builtin", action="store_true", help="Include built-in Antigravity skills")
    parser.add_argument("--json", action="store_true", help="Output JSON")
    args = parser.parse_args()

    project_dir = Path(args.project).resolve()
    skills = discover_skills(project_dir, include_builtin=args.include_builtin)

    if args.plan:
        plan = select_workflow_plan(skills, args.plan, project_dir, args.budget, args.per_phase)
        if args.json:
            print(json.dumps(plan, indent=2))
            return
        print(f"Project: {plan['project_dir']}")
        print(f"Detected Signals: {', '.join(plan['project_signals']) or 'none'}")
        print(f"Installed Skills: {plan['total_installed_skills']} (~{plan['total_installed_tokens']:,} total tokens)")
        print(f"Selected Workflow Budget: {plan['selected_tokens']:,} / {plan['token_budget']:,} tokens\n")
        print(f"{'Phase':<22} {'Skill':<30} {'Source':<13} {'Tokens':>7} {'Score':>6}  Path")
        print("-" * 118)
        for s in plan["selected"]:
            print(f"{s['phase']:<22} {s['name']:<30} {s['source']:<13} {s['total_tokens']:>7} {s['score']:>6.1f}  {s['path']}")
        return

    filtered = skills
    if args.match:
        q = args.match.lower()
        filtered = [s for s in skills if q in s["name"].lower() or q in s["description"].lower() or q in s["source"].lower()]

    if args.json:
        out = {
            "total_skills": len(filtered),
            "total_tokens": sum(s["total_tokens"] for s in filtered),
            "total_fm_tokens": sum(s["fm_tokens"] for s in filtered),
            "skills": filtered,
        }
        print(json.dumps(out, indent=2))
        return

    total_tok = sum(s["total_tokens"] for s in filtered)
    total_fm = sum(s["fm_tokens"] for s in filtered)
    print(f"Skills Found: {len(filtered)} | Metadata Tokens: ~{total_fm:,} | Full Body+Meta Tokens: ~{total_tok:,}\n")
    print(f"{'Scope':<10} {'Source':<13} {'Skill':<32} {'MetaTok':>7} {'BodyTok':>8} {'Total':>7}  Phase")
    print("-" * 105)
    for s in filtered:
        print(f"{s['scope']:<10} {s['source']:<13} {s['name']:<32} {s['fm_tokens']:>7} {s['body_tokens']:>8} {s['total_tokens']:>7}  {s['phase']}")


if __name__ == "__main__":
    main()
```

</details>

---

<div align="center">
  <sub>Built for Antigravity · Installed globally at <code>~/.gemini/config/skills/autopickskill/</code></sub>
</div>
