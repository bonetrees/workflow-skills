# workflow-skills

This repo is a Claude plugin marketplace. It holds Sim's workflow skills, each packaged as its own plugin.

## Layout

- `.claude-plugin/marketplace.json`: the catalog. One entry per plugin. Marketplace name is `bonetrees`.
- `plugins/<plugin-name>/.claude-plugin/plugin.json`: each plugin's manifest.
- `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`: the skill itself.
- `README.md`: for people browsing the repo. Install steps and one section per skill.

## Rules

- An entry's `name` in `marketplace.json` must match the `name` in that plugin's `plugin.json`. Mismatches break installs.
- Write `source` paths from the repo root (`./plugins/<name>`). Never use `..`.
- Don't put a README.md inside a skill folder. Document skills in the root README instead.
- Bump `version` in `plugin.json` on every change to a plugin, or installed users won't get the update. Patch for wording fixes, minor for new behavior.
- The SKILL.md `description` decides when Claude uses the skill. Treat edits to it as behavior changes and test them.
- No credentials, internal hostnames, or work-specific details in any skill. Everything here is public.

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` and `plugins/<name>/skills/<name>/SKILL.md`.
2. Add an entry to `marketplace.json`.
3. Add a section to the root README.
4. Validate: `claude plugin validate .`

## Testing locally

```
claude plugin validate .
claude plugin marketplace add .
claude plugin install <plugin>@bonetrees
```
