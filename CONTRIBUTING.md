# Contributing

Thank you for helping improve Thai CSS Typography. Contributions from Thai readers, designers, typographers, frontend developers, and coding-agent users are welcome.

## Ways to contribute

- Correct inaccurate Thai typography guidance.
- Add reproducible CSS or Tailwind failure cases.
- Improve installation instructions for supported coding agents.
- Clarify prompts, examples, or documentation.
- Report unsafe or overly broad file-editing behavior in the skill.

## Before opening a pull request

1. Open an issue first for large behavioral or structural changes.
2. Keep guidance concise, testable, and specific to Thai typography.
3. Preserve the approval gate: the skill must propose changes and receive explicit user approval before editing files.
4. Update `AGENTS.md`, `thai-typography-fix/SKILL.md`, and `README.md` together when behavior shared by those files changes.
5. Avoid unrelated formatting or content changes.

## Validate your changes

Run the skill validator if Codex's `skill-creator` is installed:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py \
  thai-typography-fix
```

Also check the diff for whitespace errors:

```bash
git diff --check
```

For typography-rule changes, test against Thai text containing stacked vowels and tone marks:

```text
ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ
```

## Pull request checklist

- [ ] The change is limited to Thai typography or project documentation.
- [ ] Examples include `lang="th"` where appropriate.
- [ ] Thai text does not use tight or wide letter spacing.
- [ ] The approval-before-editing behavior remains intact.
- [ ] Documentation and skill behavior agree.
- [ ] Validation commands pass.

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
