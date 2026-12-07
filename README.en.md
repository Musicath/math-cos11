# Yuxian Math Explainer

**Version v0.2.0**

Mirrors: [GitHub](https://github.com/Musicath/math-cos11) (primary) · [GitCode](https://gitcode.com/musicath/math_cos11) (sync)

An agent skill for math explanations: layered outline, self-contained step titles, think-first Q&A, interactive HTML by default.

## Contents

| File | Description |
|---|---|
| `SKILL.md` | Chinese version |
| `SKILL.en.md` | English version (rename to `SKILL.md` to install) |

## Install

### DSH / Claude and other environments that load `SKILL.md`

Put the repo into a scanned directory, for example:

```
~/.dsh/skills/math-cos11/SKILL.md
```

For Claude Code use `~/.claude/skills/<name>/SKILL.md`, or upload a zip. For the English version, copy `SKILL.en.md` to `SKILL.md` first.

### Chat models (DeepSeek, Doubao, ChatGPT web)

There is no skill loader. Paste the body of `SKILL.md` (or `SKILL.en.md`) as a prompt, then append the problem.

## Usage

Say `Explain this problem with Yuxian Math Explainer`, or just paste the problem. In an agent environment it writes an `.html` file; in a chat it outputs HTML code for you to save.

## Notes

- The `name` field in the frontmatter must be kebab-case (`math-cos11` for the Chinese file, `math-cos11-en` for the English one); directory names can be anything.
- The HTML styling is inlined in the skill file, so no extra template is needed.

## License

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), attribution: Yuxian.
