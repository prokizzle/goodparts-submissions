# Good Parts submissions

[goodparts.ai](https://goodparts.ai) asks one question: can you say these twelve things about your agents? Each statement has a page listing community skills, apps and strategies that help make it true.

This repo is where you suggest additions. **An issue is a submission.**

## Submit

[Open an issue](https://github.com/prokizzle/goodparts-submissions/issues/new/choose) and pick a form:

- **Submit a skill:** an agent skill that installs with `npx skills add <owner>/<repo> --skill <name>`
- **Submit an app or tool:** an app, MCP server or tool built for teams working with agents
- **Share a strategy:** how your team works with agents, written up somewhere public
- **Change or remove a listing:** something of yours is listed and you want it changed or taken down

Listings credit the author and link to the source. You can submit your own work, or someone else's with their OK.

## Or let your agent do it

Two skills ship with this repo:

```bash
# Check a skill against the listing rules and open a pre-filled submission form
npx skills add prokizzle/goodparts-submissions --skill submit-to-good-parts

# Review your own repo against the twelve statements and get skill suggestions
npx skills add prokizzle/goodparts-submissions --skill good-parts-review
```

Then ask your agent to "submit my skill to Good Parts" or "run a Good Parts review". The submit skill never posts for you: it opens the form, and you press Submit.

The full catalog is at [goodparts.ai/catalog.json](https://goodparts.ai/catalog.json).

## What gets listed

- **Skills:** an open-source license, a commit in the last six months, and nothing installed or run that the SKILL.md doesn't show. Skills that aren't on [skills.sh](https://skills.sh) yet are welcome; installs through `npx skills` put them on the leaderboard.
- **Apps and tools:** a public page that says what it does. Paid tools are fine; the listing says so.
- **Strategies:** a public write-up and a name to credit.

## What happens next

Each issue gets a status label:

- `status: new`: not reviewed yet
- `status: needs info`: a question for you in the comments
- `status: accepted`: it will be on the site in the next update, and the issue closes with a link
- `status: declined`: closed with the reason

Removal requests are handled first and always granted.

No GitHub account? The [Get featured](https://goodparts.ai/featured) page has an email address.

## License

The skills in `skills/` are MIT licensed. Submissions stay their authors'.
