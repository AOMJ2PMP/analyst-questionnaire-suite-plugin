# Analyst Questionnaire Suite Plugin

Codex plugin bundle for running analyst questionnaire workflows end to end.

It packages four coordinated skills:

- `analyst-questionnaire-runner`: orchestrates intake, prioritization, per-question state, review status, cross-question audit, and submission packaging.
- `analyst-grounding`: gathers audit-tagged evidence from Tencent Cloud sources.
- `analyst-wording`: turns evidence into analyst-style questionnaire answers.
- `answer-quality-checker`: lints answers and evidence packages before submission.

## Repository Layout

```text
.codex-plugin/plugin.json
skills/
  analyst-questionnaire-runner/
  analyst-grounding/
  analyst-wording/
  answer-quality-checker/
scripts/
  install-claude-skills.sh
```

## Codex Usage

The plugin manifest lives at `.codex-plugin/plugin.json` and exposes all bundled skills from `./skills/`.

The intended entrypoint for a full questionnaire is `analyst-questionnaire-runner`. Use the sub-skills directly for narrower tasks:

- evidence only: `analyst-grounding`
- wording only: `analyst-wording`
- lint only: `answer-quality-checker`

## Claude / Claude Code Usage

Claude Code skill discovery expects skill folders under `~/.claude/skills/`. After cloning this repository, run:

```bash
./scripts/install-claude-skills.sh
```

That script symlinks the four bundled skill folders into `~/.claude/skills/`.

If you prefer copying instead of symlinking, copy each folder under `skills/` into `~/.claude/skills/` with the same directory names.

## Source Repositories

This bundle was consolidated from:

- https://github.com/AOMJ2PMP/analyst-questionnaire-runner-skill
- https://github.com/AOMJ2PMP/analyst-grounding-skill
- https://github.com/AOMJ2PMP/analyst-wording-skill
- https://github.com/AOMJ2PMP/answer-quality-checker-skill
