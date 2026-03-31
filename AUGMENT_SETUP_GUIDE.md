# Augment IDE Setup Guide — JetBrains & Workflow

> Manual steps that complement the file-based setup (.augmentignore, CLAUDE.md, .augment/rules/).
> Do these once globally, not per repo.

---

## 1. JetBrains User Guidelines (Global — One-Time)

These instructions persist across all repos in your JetBrains IDE.

### Where to set

```
JetBrains IDE → Settings/Preferences → Tools → Augment → User Guidelines
```

### What to paste

```
Optimize for minimal context usage.

Start from the currently open file and direct imports only.
Avoid repo-wide exploration unless necessary.

Prefer minimal changes over refactoring.
Do not upgrade dependencies unless explicitly requested.

Avoid scanning:
- generated files
- tests and snapshots
- coverage reports
- bulky documentation
- lock files

Mirror existing repo patterns before introducing new abstractions.
Prefer action over long reasoning chains.
Ask for clarification instead of exploring the entire repo.
```

### Why this works

User Guidelines are injected into every Augment request as system context.
They steer the agent toward narrow retrieval before it even sees your prompt.
This is free — no file indexing cost, just behavioral control.

---

## 2. Workflow Habits (Behavioral — No Setup Needed)

These habits reduce credits more than any config file.

### Use short-lived chats

| Instead of                        | Do this                          |
|----------------------------------|----------------------------------|
| One long thread for everything   | New chat per task                |
| Continuing after a big refactor  | New chat after major changes     |
| Debugging in the same thread     | New chat for each debug session  |

**Why:** Long threads accumulate context. Every message re-sends prior context.
A 20-message thread costs ~5-10x more than 4 separate 5-message chats.

### Use narrow prompts

| Bad prompt                       | Better prompt                                        |
|----------------------------------|------------------------------------------------------|
| "Investigate the auth bug"       | "Start from AuthProvider.tsx and direct imports only" |
| "Fix the build"                  | "Check the TypeScript error in GameScene.ts line 45" |
| "Add a feature"                  | "Add a mute button to SettingsOverlay.ts"            |

**Why:** Broad prompts trigger repo-wide retrieval scans.
Narrow prompts tell the agent exactly where to look.

### Split work into phases

Use separate chats for:
1. **Planning** — "What would need to change to add X?"
2. **Implementation** — "Implement the plan from the previous chat" (paste summary)
3. **Fixes** — "Fix the TypeScript error in file Y"

### Prompt prefix for expensive tasks

When asking the agent to do something complex, prepend:

```
Start narrow. Use currently open file and direct imports only.
Avoid repo-wide search. Prefer minimal change.
Do not inspect generated/test files unless needed.
```

---

## 3. RTK (Rust Token Killer) — Optional

RTK compresses terminal command output before it reaches the AI context.
Only useful if Augment frequently runs terminal commands in your workflow.

### When to install

- Your agent runs `git diff`, `git status`, test suites, or lint frequently
- Build/test output is noisy (hundreds of lines)
- You frequently ask the agent to inspect CLI results

### When to skip

- Your work is mostly code editing and questions
- Terminal usage is light
- You want minimal tooling

### Install

```bash
brew install rtk
```

Or:

```bash
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
```

Verify:

```bash
rtk --version
rtk gain       # shows token savings stats
```

### How to use with Augment

RTK has no native Augment integration. Use it manually:

**Option A — Tell the agent to prefix commands:**
When asking Augment to run terminal commands, say:
"Use `rtk` prefix for verbose commands like git diff, test runs, etc."

**Option B — Use RTK yourself in the IDE terminal:**
Run `rtk git diff`, `rtk npm test`, etc. yourself, then ask Augment about the results.

### Good commands for RTK

```bash
rtk git status
rtk git diff
rtk git log --oneline
rtk npm test
rtk npx tsc --noEmit
rtk npx eslint src/
rtk dotnet test        # .NET repos
rtk dotnet build       # .NET repos
```

### What RTK does NOT help with

- Augment's code indexing and retrieval (use .augmentignore for that)
- Long chat context bloat (use short chats)
- Broad prompt retrieval (use narrow prompts)

---

## 4. SmartTree MCP — Optional

SmartTree gives Augment a structured repo exploration tool via MCP.

### When to install

- You frequently ask "what's the structure of X folder?"
- Working in unfamiliar repos
- You want the agent to explore structure without reading every file

### Install

```bash
curl -sSL https://raw.githubusercontent.com/8b-is/smart-tree/main/scripts/install.sh | bash
```

Verify:

```bash
st --version
```

### Connect to Augment (JetBrains)

```
JetBrains IDE → Augment panel → Gear icon → MCP → Add
```

- **Name:** `SmartTree`
- **Command:** `st`
- **Args:** `--mcp`

Save and restart Augment panel.

### When to use

Ask the agent: "Use SmartTree to explore the folder structure of src/components/"
This is cheaper than the agent reading every file to understand layout.

---

## 5. Priority Order (What Saves the Most Credits)

| Priority | Action                     | Impact   | Type           |
|----------|---------------------------|----------|----------------|
| 1        | `.augmentignore`          | 20–40%   | File (per repo)|
| 2        | Short chats               | 10–20%   | Behavioral     |
| 3        | Narrow prompts            | 15–30%   | Behavioral     |
| 4        | JetBrains User Guidelines | 5–10%    | One-time setup |
| 5        | `CLAUDE.md` + rules       | 5–15%    | File (per repo)|
| 6        | Smaller workspace scope   | 20–30%   | Behavioral     |
| 7        | RTK                       | 5–10%    | Optional tool  |
| 8        | SmartTree                 | 5–15%    | Optional tool  |

**Combined realistic savings: 40–70%**

---

## 6. New Repo Checklist

When starting work in a new repo:

### Files to create (copy from this repo and adjust)

- [ ] `.augmentignore` — copy, uncomment relevant section, add repo-specific entries
- [ ] `CLAUDE.md` — uncomment the matching template, fill in `{{PLACEHOLDERS}}`
- [ ] `.augment/rules/00-global-always.md` — copy as-is, no changes needed
- [ ] `.augment/rules/10-repo.md` — write from scratch for the repo (use CLAUDE.md template as guide)

### One-time (already done if you followed this guide)

- [ ] JetBrains User Guidelines set
- [ ] RTK installed (optional)
- [ ] SmartTree MCP connected (optional)

### Every session

- [ ] New chat per task
- [ ] Narrow prompts with file paths
- [ ] Split planning / implementation / fixes into separate chats

