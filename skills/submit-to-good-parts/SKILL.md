---
name: submit-to-good-parts
description: Submit an agent skill, app, tool or team strategy to goodparts.ai. Use when someone wants their skill or tool listed on Good Parts, asks how to get featured, or wants to check a skill meets the listing rules before submitting. Checks the listing rules, picks the right statement, and opens a pre-filled submission form for the person to review and send.
---

# Submit to Good Parts

[goodparts.ai](https://goodparts.ai) lists community skills, apps and strategies under twelve statements about working with AI agents. Submissions are GitHub issues on `prokizzle/goodparts-submissions`. This skill checks a submission, then opens the right form already filled in. The person reviews it and presses Submit. Never submit on their behalf without that.

## 1. Find out what they're submitting

Ask only for what you can't find yourself:

- **Skill:** the repo (`owner/repo`) and the skill name. If they're in the skill's repo, read it from there.
- **App or tool:** the name and a public link.
- **Strategy:** a link to a public write-up and how they want to be credited.

## 2. Check the listing rules (skills)

Run each check and keep the evidence:

1. **It installs.** `npx skills add <owner>/<repo> --list` lists the skill name. If not, stop and say what the CLI printed.
2. **License, activity, not archived.** `gh api repos/<owner>/<repo> --jq '[.license.spdx_id, .pushed_at, .archived]'`. Needs a license, a push in the last six months, and `archived: false`.
3. **No hidden steps.** Read the skill's `SKILL.md` and every script in its folder. Flag anything that installs packages, downloads code, or runs commands the `SKILL.md` doesn't show the reader. Report these. Don't run them.
4. **Permission.** Ask whether they wrote it or have the author's OK. Required.

If a check fails, tell them what to fix and stop. Don't open the form for a skill that fails.

For apps, check the link loads and says what the tool does. For strategies, check the write-up is public.

## 3. Pick the statement

Fetch `https://goodparts.ai/catalog.json`. It lists the twelve statements with their sub-categories and the skills already listed. Pick the statement the submission most directly makes true, and a sub-category if one fits. Check it isn't already listed (match `repo` and `skill`). Say which statement you picked and why in one line, so they can change it.

The form's dropdown wants the exact option text: the two-digit number, the area, a colon, then the claim. For example `07 Approval: Risky actions wait for a person; routine ones don't.`

## 4. Open the pre-filled form

Build the URL. Every value must be URL-encoded:

```
https://github.com/prokizzle/goodparts-submissions/issues/new?template=1-skill.yml&title=[Skill] <skill>&repo=<repo url>&skill=<skill>&statement=<option text>&subcategory=<sub-category>&summary=<one or two sentences>&needs=<what it needs>
```

Templates and their field ids:

| Template | Fields |
|---|---|
| `1-skill.yml` | `repo`, `skill`, `statement`, `subcategory`, `summary`, `needs` |
| `2-app.yml` | `name`, `url`, `statement`, `summary`, `pricing` |
| `3-strategy.yml` | `url`, `statement`, `summary`, `credit` |

Write the summary in plain words: what the skill does, not how good it is.

Show them the summary and the statement, then ask: "Open the form in your browser?" On yes, open it (`open` on macOS, `xdg-open` on Linux, otherwise print the link). The checkboxes stay for them to tick. Tell them the form only posts when they press Submit.

## Rules

- Never create the issue yourself with `gh issue create`. The person submits through the form.
- Don't install the skill to check it. `--list` is enough.
- Don't pad the summary with praise, stars or claims the repo doesn't make.
