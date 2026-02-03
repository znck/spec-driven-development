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

Copy the `spec/` folder into your project:

```bash
curl -L https://github.com/znck/spec-driven-development/archive/main.tar.gz | tar -xz --strip-components=2 -C . spec-driven-development-main/spec
```

Or clone and copy manually:

```bash
git clone https://github.com/znck/spec-driven-development.git
cp -r spec-driven-development/spec ./spec
```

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

After setup, your spec folder will contain:

```
spec/
├── CLAUDE.md                    # Instructions for Claude Code
├── README.md                    # Product overview (you create this)
├── features/
│   ├── README.md                # Feature index
│   └── YYYY-MM-DD-<name>.md     # Individual feature specs
├── decision-records/
│   ├── README.md                # Decision index
│   └── YYYY-MM-DD-<name>.md     # Individual decisions
└── skills/                      # Agent Skills (agentskills.io format)
    ├── spec-feature-writer/
    │   └── SKILL.md
    ├── spec-decision-writer/
    │   └── SKILL.md
    ├── spec-e2e-test-generator/
    │   └── SKILL.md
    └── spec-maintenance/
        └── SKILL.md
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

The skills in `spec/skills/` can be modified to match your team's conventions. The templates are intentionally minimal—extend them as needed.

## License

MIT
