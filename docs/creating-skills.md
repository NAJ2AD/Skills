# Creating skills

A skill is a focused set of instructions and optional resources that helps an agent perform a recurring task.

## Add a skill

1. Choose a specific task and a short lowercase, hyphenated name.
2. Create `skills/<name>/SKILL.md`, starting with the [template](../templates/skill-template.md). Set `name` to the folder name and write a description that says both what the skill does and when to use it.
3. Write concise, actionable instructions. Include decision points and any checks needed to judge the result.
4. Add `scripts/`, `references/`, or `assets/` inside the skill only if useful. Link to relevant files from `SKILL.md`.
5. Try the skill on a representative request, check the result, and revise it. Test any scripts you include.
6. Add a link and a short description to the skill index in the root README.

Keep each skill self-contained. Avoid committing secrets, private information, or material you do not have permission to share: this repository is public.

## Compatibility

Skill formats, installation paths, and supported metadata vary between agent products. Check the intended agent's documentation before distributing or installing a skill. The template is a starting point, not a guarantee of compatibility with every agent.
