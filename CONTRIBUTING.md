# Contributing

For a new skill, describe the task it handles, when an agent should use it, and what result the user should receive. Include a sample prompt and describe how you verified the result.

Keep each skill self-contained under `skills/<skill-name>/`. Its `SKILL.md` should contain a matching `name` and a `description` in the YAML front matter. Include any resources the instructions reference in the same skill directory.

For changes to Full Feature Sunset, use a disposable test project with a retired workflow and a working replacement. Confirm that the skill can be invoked explicitly, traces related code before editing, and preserves behavior shared with the replacement.

In your pull request, summarize the behavior change and include the prompt and verification results.
