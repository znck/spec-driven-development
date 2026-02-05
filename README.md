# Specification-Driven Development for Claude Code

A lightweight framework for AI-assisted software development where **specs precede code**.

## What is This?

This project provides a set of instructions and skills for [Claude Code](https://claude.ai/claude-code) that enforce a specification-driven workflow. Instead of jumping straight into implementation, Claude will:

1. **Draft** a spec with you through conversation
2. **Lock** the acceptance criteria before coding
3. **Implement** exactly what was specified
4. **Test** against the acceptance criteria
5. **Activate** the feature when verified

## Why Spec-Driven Development?

- **Alignment**: You and Claude agree on what "done" means before writing code
- **Traceability**: Every feature has documented acceptance criteria
- **Quality**: Tests map directly to user-facing requirements
- **History**: Decision records capture the "why" behind architectural choices

## Installation

Tell Claude Code:

```
Setup github.com/znck/spec-driven-development
```

Claude will read this README and configure your project automatically.

### Manual Installation

Copy the `spec/` folder into your project:

```bash
curl -L https://github.com/znck/spec-driven-development/archive/main.tar.gz | tar -xz --strip-components=1 -C . spec-driven-development-main/spec
```

Or clone and copy manually:

```bash
git clone https://github.com/znck/spec-driven-development.git
cp -r spec-driven-development/spec ./spec
```

Then follow the steps in [Setup Instructions for Claude](#setup-instructions-for-claude) below.

---

## Setup Instructions for Claude

> **These instructions are for Claude Code.** When a user asks you to "Setup github.com/znck/spec-driven-development", follow every step below in the user's project directory.

### Step 1: Download the spec folder

```bash
curl -L https://github.com/znck/spec-driven-development/archive/main.tar.gz | tar -xz --strip-components=1 -C . spec-driven-development-main/spec
```

This places the `spec/` folder (with `CLAUDE.md`, skills, etc.) in the project root.

### Step 2: Move skills to `.claude/skills/`

Claude Code discovers skills from `.claude/skills/`. Move them out of `spec/`:

```bash
mkdir -p .claude/skills
cp -r spec/skills/* .claude/skills/
rm -rf spec/skills
```

### Step 3: Add spec instructions to project CLAUDE.md

The file `spec/CLAUDE.md` contains the spec-driven workflow rules Claude must follow. Append its contents to the project's root `CLAUDE.md` so Claude always sees them:

- If `CLAUDE.md` **exists** in the project root, append a blank line and the full contents of `spec/CLAUDE.md` to it.
- If `CLAUDE.md` **does not exist**, copy `spec/CLAUDE.md` to `./CLAUDE.md`.

After appending/copying, **delete** `spec/CLAUDE.md` (the instructions now live in the root).

### Step 4: Scaffold spec directory structure

Create the following files if they don't already exist. For **existing projects**, explore the codebase first and fill in the product name, description, workflows, and constraints. For **new projects**, use placeholders.

#### `spec/README.md` — Product overview

```markdown
# [Product Name]

[One-paragraph product description]

## User Workflows

### [Workflow Name]
[Description linking to relevant features]

## Constraints & Non-Goals

**Does not do:**
-

**Operating constraints:**
-

## Features

See [features/README.md](features/README.md)

## Decisions

See [decision-records/README.md](decision-records/README.md)

## Recent Changes

(none yet)
```

#### `spec/features/README.md` — Feature index

```markdown
# Features

## WIP

| Feature | Started | Detail |
|---------|---------|--------|

## Active

| Feature | Started | Detail |
|---------|---------|--------|

## Inactive

| Feature | Detail |
|---------|--------|
```

#### `spec/decision-records/README.md` — Decision index

```markdown
# Decision Records

## Active

| Decision | Domain | Date | Detail |
|----------|--------|------|--------|

## Superseded

| Decision | Superseded By |
|----------|---------------|
```

### Step 5: Create origin records for existing projects

If the project has an **existing codebase**, explore it and create origin records to document what already exists:

- For each major existing feature, create a spec file at `spec/features/0000-01-01-<name>.md` with `Status: Active` and document its behavior and acceptance criteria. Mark all criteria as checked (`[x]`).
- For any notable architectural decisions already embedded in the codebase, create a decision record at `spec/decision-records/0000-01-01-<name>.md`.
- Update the index files (`spec/features/README.md` and `spec/decision-records/README.md`) with these entries.

If the project is **new/empty**, skip this step.

### Step 6: Verify

Confirm the final directory structure looks like this:

```
.claude/
└── skills/
    ├── spec-feature-writer/
    │   └── SKILL.md
    ├── spec-decision-writer/
    │   └── SKILL.md
    ├── spec-e2e-test-generator/
    │   └── SKILL.md
    └── spec-maintenance/
        └── SKILL.md
CLAUDE.md                           # Contains spec-driven workflow rules
spec/
├── README.md                       # Product overview
├── features/
│   ├── README.md                   # Feature index
│   └── (feature specs...)
└── decision-records/
    ├── README.md                   # Decision index
    └── (decision records...)
```

### Step 7: Commit

Stage all new/modified files and commit:

```
Add spec-driven development framework

Set up spec-driven development workflow with feature specs,
decision records, and Claude Code skills.
```

### Done

Tell the user: "Spec-driven development is configured. Use `/spec-feature-writer` to draft your first feature spec."

## Usage

Once installed, Claude Code will automatically follow the spec-driven workflow when you request significant changes.

### Skills

| Skill                      | Purpose                           |
| -------------------------- | --------------------------------- |
| `/spec-feature-writer`     | Draft feature specifications      |
| `/spec-decision-writer`    | Document architectural decisions  |
| `/spec-e2e-test-generator` | Generate E2E tests from specs     |
| `/spec-maintenance`        | Update indices, activate features |

### Example Workflow

```
You: Add a dark mode toggle to the app

Claude: I'll help you add dark mode. Let me draft a spec first.
        [Asks clarifying questions about user value, behavior, edge cases]
        [Drafts spec with acceptance criteria]

You: Looks good, let's build it

Claude: SPEC LOCK - Confirming acceptance criteria:
        - [ ] User can toggle between light and dark mode
        - [ ] System remembers preference across sessions
        - [ ] Toggle is accessible from settings page

        Proceeding with implementation...
        [Implements feature]
        [Generates tests]
        [Asks for confirmation to activate]

You: Yes, activate it

Claude: [Marks criteria as complete, updates status to Active]
```

## Project Structure

After setup, your project will contain:

```
.claude/
└── skills/                         # Claude Code skills
    ├── spec-feature-writer/
    │   └── SKILL.md
    ├── spec-decision-writer/
    │   └── SKILL.md
    ├── spec-e2e-test-generator/
    │   └── SKILL.md
    └── spec-maintenance/
        └── SKILL.md
CLAUDE.md                           # Spec-driven workflow rules
spec/
├── README.md                       # Product overview
├── features/
│   ├── README.md                   # Feature index
│   └── YYYY-MM-DD-<name>.md        # Individual feature specs
└── decision-records/
    ├── README.md                   # Decision index
    └── YYYY-MM-DD-<name>.md        # Individual decisions
```

## Spec States

| State        | Editable | Description                                         |
| ------------ | -------- | --------------------------------------------------- |
| **WIP**      | ✅       | Work in progress, can be edited freely              |
| **Active**   | ❌       | Implemented and verified, create new spec to change |
| **Inactive** | ❌       | Deprecated, can only append reason                  |

## When to Use

**Use spec-driven development for:**

- New user-facing functionality
- Behavior changes users will notice
- Architectural decisions
- Multi-component changes

**Skip for:**

- Bug fixes
- Small tweaks
- Documentation updates

## Customization

The skills in `.claude/skills/` can be modified to match your team's conventions. The templates are intentionally minimal—extend them as needed.

## License

MIT
