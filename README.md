# Indie Dev Skills

Practical agent skills for indie developers who build, launch, and maintain software.

## Skills

| Skill | What it does |
| --- | --- |
| [Full Feature Sunset](skills/full-feature-sunset/SKILL.md) | Removes a retired feature end to end and verifies that its replacement and shared behavior still work. |

## Install in Codex

From the project where you want to use the skill, run the following with `npx`.

```sh
npx skills add cx-qk/indie-dev-skills --skill full-feature-sunset --agent codex
```

You can also copy the entire `skills/full-feature-sunset` directory into your project's `.agents/skills/` directory.

## Use Full Feature Sunset

Invoke `$full-feature-sunset` explicitly in Codex. Name the feature you are retiring and describe any behavior that should be preserved.

> $full-feature-sunset Retire the legacy CSV upload form. Keep the new import wizard, upload progress, and shared error messages.

The skill traces the old feature through its UI, state, API calls, and tests. It then removes the retired paths and checks that the remaining workflow still works.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose a skill or improve a workflow.

## License

[MIT](LICENSE)
