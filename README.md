# Authoring Issues and PRs

Turn a failing run, a patch, or a review finding into a GitHub post a
maintainer can act on. The skill distinguishes a verified repro from a
suspected cause and checks PR claims against the actual diff and tests.

- “Draft an issue for this interrupted download. Can you reproduce it with
  a small file?”
- “Write the PR description against the previous branch in the stack.
  Which part of #42 does this fix?”
- “Draft a review comment on the retry loop. Check whether someone already
  raised this.”

A draft stays in chat unless you ask to publish or edit on GitHub. For live
changes, the agent needs access to the target repo. It checks existing
labels and reads back the result. [Unslop](https://github.com/crypdick/unslop)
is optional for the final editing pass.

## Install

Choose one method per client. Both plugins load the same
[skill](skills/authoring-issues-and-prs/SKILL.md). The commands below use
SSH access to this private repository.

### Codex

```sh
codex plugin marketplace add git@github.com:crypdick/authoring-issues-and-prs-skill.git
codex plugin add authoring-issues-and-prs@authoring-issues-and-prs
```

### Claude Code

```sh
claude plugin marketplace add git@github.com:crypdick/authoring-issues-and-prs-skill.git
claude plugin install authoring-issues-and-prs@authoring-issues-and-prs --scope user
```

### Standalone skill

Copy the entire [authoring-issues-and-prs directory](skills/authoring-issues-and-prs)
into your agent's skills folder (for example, `~/.codex/skills/`). Keep the
[issue](skills/authoring-issues-and-prs/references/issues.md) and
[PR](skills/authoring-issues-and-prs/references/pull-requests.md) guides
alongside `SKILL.md` in `references/`.

## Development

Run `uvx prek==0.6.0 install` once, then `uvx prek==0.6.0 run --all-files`
for the same checks as [CI](.github/workflows/quality.yml).

After checks pass on `main`, CI keeps the initial version or bumps the
patch version on subsequent pushes. To choose a higher version, change
both plugin manifests and the Claude marketplace listing together.
CI commits the version to `main` without creating a tag or GitHub Release.
