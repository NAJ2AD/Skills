# Skills

A collection of reusable instructions and resources for AI agents.

## Organization

- [skills/](skills/): one folder per skill.
- [docs/creating-skills.md](docs/creating-skills.md): how to design, add, and check a skill.
- [templates/skill-template.md](templates/skill-template.md): a starting point for a new skill's `SKILL.md`.

Add each skill under `skills/<skill-name>/` using a short lowercase, hyphenated name. Keep its instructions and any resources together:

```text
skills/
  skill-name/
    SKILL.md
    scripts/       # optional: reusable scripts
    references/    # optional: supporting information
    assets/        # optional: templates and other output files
```

Add optional folders only when the skill needs them. For larger collections, an index or categories can be added when they make the skills easier to find.

## Using a skill

Open its `SKILL.md` to see what it does and how it should be used. Installation and discovery differ by agent; follow the documentation for the agent you use. Storing a skill here does not automatically install it in ChatGPT, Codex, or another agent.

## Public repository

This repository is public. Review contributions for private information, credentials, proprietary material, and permissions before committing them.

## Skill index

- [Plant Simulation Guide](skills/plant-simulation-guide/SKILL.md): Plan, build, troubleshoot, and analyze Tecnomatix Plant Simulation projects.
