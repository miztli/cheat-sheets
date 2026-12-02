# Rosetta Framework

It's a set of tools that plugs into your agents: Claude Code, Cursor, GitHub Copilot, Codex, Antigravity, and other MCP-compatible agents.

What rosetta will plug into your coding agents:
- Architecture and conventions.
- Patterns and libraries.
- Avoid code duplication.
- Keeps HITL, makes the agent propose a plan and asks you to approve it.
- Add reviewers to check its own work in the same breath. A fresh reviewer double-checks it.
- Tests and validates with real evidence.

The plugin teaches the agent how to think, not what to do.

Every kind of task follows the same five phases, with approval gates where your judgment matters:

```text
Prepare  →  Research  →  Plan  →  Act  →  Validate
(context)   (discover)   (specs)  (build)  (run & verify)
              ▲                ▲
              you review the plan before any code is written
```

### Prepare
Initialize the plugin in the repo.

##### Setup Existing Project
Initialize this repository using the respective Rosetta workflow

##### Setup New Project
`Initialize this repository using the respective Rosetta workflow, this is a new repository, target tech stack: ..., target architecture: ..., business context: ...`

Files that were created:

```text
/agents
  IMPLEMENTATION.md
    -> init-workspace-flow-state.md -> Agent milestones during init-workspace-flow execution. Status of the overall task in case session is restarted. Executed phases and output files produced.  
  MEMORY.md 
    -> Agents memory reusable across sessions. Failure root causes converted into preventive rules
    -> What worked
    -> Discoveries (usage / reasons / problems)
/docs
    ARCHITECTURE.md 
      -> Describes the target state. Record the technical facts about the project. [Setup the repository](https://griddynamics.github.io/rosetta/docs/configuration/)
      -> Technical architecture, module boundaries, workspace structure, testing, styling, SDLC how-tos.
    ASSUMPTIONS.md
      -> Register of unknowns, open decisions, and assumptions not settled in requirements
    CODEMAP.md
      -> Auto-generated structural map. Tells the agent where to find files: docs (planning, state, documentation), workspace, rules, etc.
    CONTEXT.md 
      -> Records engineering behaviour: Jira lookup, confluence references, create specifications, build, test, PR. 
      -> Business context, users, and expected behavior about the project. [Setup the repository](https://griddynamics.github.io/rosetta/docs/configuration/)
    DEPENDENCIES.md
      -> Documents direct dependencies (not transitive)
    TECHSTACK.md
      -> technology stack per layer, detected (current) and planned (target)
    TODO.md
```

##### Requirements authoring or review

Proposed workflow: `/requirements-authoring-flow`

Usage: Use this workflow for end-to-end requirements work: creating, updating, improving, reviewing, refactoring, or validating requirements.

Docs: [requirements-authoring-flow](https://griddynamics.github.io/rosetta/docs/requirements-authoring-flow/)

### Research
The agent figures out what to change and writes it up.

### Plan

### Act

### Validate

https://griddynamics.github.io/rosetta/docs/usage-guide/#workflows