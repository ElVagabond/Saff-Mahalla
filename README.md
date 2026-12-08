# Saff Mahalla

Start with the [project context and engineering review](CONTEXT.md), then read the [product plan](plan.md), [design specification](design.md), and [implementation draft](implementation.md).

## Codex development setup

This repository uses [gstack](https://github.com/garrytan/gstack) for engineering planning, code review, and QA. The setup below pins gstack to the reviewed release, `v1.109.1.0`.

From the root of a fresh clone, with Git, Codex CLI, and Bun 1.4.2 or later on your PATH, run:

```sh
mkdir -p .agents/skills
printf '\n/.agents/skills/gstack\n/.agents/skills/gstack-*\n' >> "$(git rev-parse --git-path info/exclude)"
git clone --depth 1 --branch v1.109.1.0 https://github.com/garrytan/gstack.git .agents/skills/gstack
(cd .agents/skills/gstack && ./setup --host codex --no-team)
.agents/skills/gstack/setup --status
```

For headless environments where Playwright cannot download Chromium, add `--no-browser` to the setup command. Browser QA requires a working Chromium installation.

| When | Codex skill |
| --- | --- |
| Before implementing a feature | `$plan-eng-review` checks the technical plan, edge cases, and test coverage. |
| Before opening a pull request | `$review` reviews the branch diff and can apply straightforward fixes. |
| Once a preview is running | `$qa` exercises the app and verifies fixes. |
| When the branch is ready to publish | `$gstack-ship` runs release checks, pushes the branch, and creates or updates the pull request. |
