# Augment Repo Runbook — Step-by-Step

> Exact steps and prompts for setting up Augment credit optimization in any repo.
> Three scenarios: Existing repo, Brand new repo, Cloned/inherited repo.

---

## Scenario A: Existing Repo (you already have code)

### Step 1 — Copy starter files from this repo

Copy these files to your target repo root:

```
.augmentignore          → target repo root
CLAUDE.md               → target repo root
.augment/rules/00-global-always.md → target repo .augment/rules/
```

### Step 2 — Configure .augmentignore

Open `.augmentignore` in the target repo. Do the following:

1. **Keep Section 1 (Universal)** — always active, no changes
2. **Comment out Section 2** — it's for Capacitor+Phaser, not your repo
3. **Uncomment the section matching your repo type:**
   - Section 3: Next.js + Storyblok
   - Section 4: Next.js + Storybook
   - Section 5: GraphQL / Codegen
   - Section 6: .NET Solutions
   - Section 7: React Native + Expo
   - Section 8: NPM Packages
4. **Add repo-specific entries** at the bottom (large data folders, generated output, etc.)

### Step 3 — Configure CLAUDE.md

Open `CLAUDE.md` in the target repo. Do the following:

1. **Delete everything above the `<!-- BOILERPLATE TEMPLATES -->` comment block**
2. **Find the template matching your repo type** and uncomment it
3. **Fill in all `{{PLACEHOLDER}}` values** with your repo's actual paths and patterns
4. **Delete all other commented templates** you don't need

### Step 4 — Create repo-specific rules

Open a **new Augment chat** in the target repo and paste this prompt:

```
Read CLAUDE.md and .augmentignore in this repo.

Now create the file .augment/rules/10-repo.md for THIS repo.

Use the same format as the CLAUDE.md content but make it a concise
agent-focused rules file. Include:
- Quick orientation (what this repo is, stack, entry point)
- "Where to Start" table mapping task types to starting files
- Key patterns used in this repo (state management, API patterns, etc.)
- "Do Not Touch" list (generated files, migrations, etc.)

Keep it under 50 lines. Be specific to this repo's actual file structure.
Do not include boilerplate templates.
```

### Step 5 — Verify

Open a new Augment chat and ask:

```
What files does this repo have for Augment configuration?
List them and summarize what each one does.
```

The agent should find: `.augmentignore`, `CLAUDE.md`, `.augment/rules/00-global-always.md`, `.augment/rules/10-repo.md`

---

## Scenario B: Brand New Repo (starting from scratch)

### Step 1 — Initialize the project

Create your repo, initialize with your framework (`npx create-next-app`, `dotnet new`, `expo init`, etc.)

### Step 2 — Copy starter files

Same as Scenario A Step 1. Copy from this repo:

```
.augmentignore
CLAUDE.md
.augment/rules/00-global-always.md
```

### Step 3 — Configure .augmentignore and CLAUDE.md

Same as Scenario A Steps 2-3. Uncomment the right sections, fill placeholders.

### Step 4 — Let Augment create repo-specific rules

Once you have some initial code structure, open Augment and paste:

```
This is a brand new repo. Read CLAUDE.md and .augmentignore.

Create .augment/rules/10-repo.md for this repo based on the current
file structure. Use the same format as the CLAUDE.md content:
- Quick orientation
- Where to Start table
- Key patterns
- Do Not Touch list

Keep it under 50 lines. If the repo is still mostly empty, note which
sections to fill in later as the codebase grows.
```

### Step 5 — As the repo grows

After adding significant new modules or systems, open a new chat:

```
Read .augment/rules/10-repo.md and CLAUDE.md.
Update them to reflect the current file structure.
Do not remove existing content unless it's outdated.
Add new entry points and patterns that are missing.
```

---

## Scenario C: Cloned/Inherited Repo (unfamiliar codebase)

### Step 1 — Copy starter files

Same as Scenario A Step 1.

### Step 2 — Configure .augmentignore

Same as Scenario A Step 2, but add this extra step:

Open Augment and ask:

```
Audit this repo's file structure for .augmentignore optimization.

List folders and file patterns that should be added to .augmentignore:
- Build output directories
- Generated code directories
- Large data/fixture files
- Binary assets
- Test artifacts

Only list additions. Do not remove existing entries.
Output as gitignore-format lines I can paste.
```

Paste the output into `.augmentignore` Section "REPO-SPECIFIC ADDITIONS".

### Step 3 — Let Augment create CLAUDE.md and rules

```
This is an inherited repo I'm learning. Read .augmentignore and
.augment/rules/00-global-always.md.

Now do two things:

1. Create CLAUDE.md with:
   - What this repo is (1-2 sentences)
   - Architecture overview (key directories and what they contain)
   - Entry points by task type
   - Editing rules (patterns to follow, files not to edit)
   - Do Not list

2. Create .augment/rules/10-repo.md with:
   - Quick orientation
   - Where to Start table
   - Key patterns
   - Do Not Touch list

Keep CLAUDE.md under 150 lines. Keep 10-repo.md under 50 lines.
Be specific to actual files and directories in this repo.
```

---

## Exact Prompts for Common Situations

### "I added a new major feature/module"

```
Read CLAUDE.md and .augment/rules/10-repo.md.
Update both files to include [FEATURE NAME] which lives in [PATH].
Add it to the architecture overview and entry points table.
Do not remove or change existing content.
```

### "I want to audit my .augmentignore"

```
Compare .augmentignore against the actual repo file tree.
List any directories or file patterns that:
1. Are in .augmentignore but don't exist in the repo (dead entries)
2. Exist in the repo but should be ignored (noisy/generated/binary)
Output as two lists. Do not modify the file yet.
```

### "This chat is getting expensive, start over"

Start a new chat. Paste:

```
Start narrow. Read CLAUDE.md and .augment/rules/10-repo.md first.
Then: [YOUR ACTUAL REQUEST]
```

