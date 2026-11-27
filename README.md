# Release Field Skills

Three agent skills for the gap between “the tests passed” and “this works for someone who already uses the software.”

| When you need to know… | Use |
|---|---|
| Can a user install this build or update to it? | [Verify the shipped artifact](skills/verify-shipped-artifact/SKILL.md) |
| Does the published number describe the program we ship? | [Reproduce a benchmark claim](skills/reproduce-benchmark-claim/SKILL.md) |
| Will an older client or an existing file still work? | [Check the upgrade contract](skills/check-upgrade-contract/SKILL.md) |

## Try one

With Node.js 22.20 or later, run this command in your project directory to install the compatibility skill for Claude Code:

```sh
npx --yes skills@1.8.1 add NetBr3ak/release-field-skills --skill check-upgrade-contract --agent claude-code --yes
```

This installs into the current project, not your global configuration. Replace
`check-upgrade-contract` with one of the other skill names to install that
skill instead. You can also clone this repository and copy the skill directory
into your project's `.claude/skills/` directory.

In Claude Code, ask:

> /check-upgrade-contract The new reader opens files written by the new writer. Check whether it also reads a file written by the last release.

The skills use the [Agent Skills format](https://agentskills.io/specification). Each is a standalone Markdown file. They don't install hooks, upload logs, or deploy anything. You can also read one as a checklist without an agent.

[MIT license](LICENSE)
