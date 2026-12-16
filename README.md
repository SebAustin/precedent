# Precedent

Precedent checks every Jira issue against the decisions your team has already accepted in Confluence, and tells you when new work collides with one. Each alert quotes the decision word for word, says who decided and when, and can be resolved in one click.

Built for Codegeist 2026 as an Atlassian Forge app (Apps for Software Teams, with a Rovo agent).

![A new Jira issue is checked within seconds and flagged for conflicting with the team's EU data-residency decision](docs/media/live-catch.gif)

## What it does

- Reads decisions where they already live: Confluence pages labelled `decision`, with a small properties table (Status, Decided on, Deciders).
- Checks each new or edited Jira issue automatically and shows a Conflicts or Related verdict for each relevant decision in the issue's Precedent section, with a status lozenge in the sidebar.
- Shows an alert only when it can quote the decision. A verdict whose citation isn't in the decision text is dropped.
- Lets people resolve a conflict three ways: Acknowledge it, dismiss it as not a conflict (with a reason), or propose superseding the decision. A proposal drafts a replacement decision in Confluence; once a person rewrites it and sets it to Accepted, the old decision is marked Superseded and the issue's conflict reads "No longer accepted".
- Adds a Confluence byline to each decision page listing the issues that challenged it.
- Includes a Rovo agent that explains a check, finds decisions on a topic, re-checks an issue, and can acknowledge a conflict or draft a supersession after Rovo asks you to confirm.
- Shows who shaped a decision, and their teams, from the Teamwork Graph when the site has it.
- Loads a sample workspace (a fictional fintech team, "Lumen Pay", with 7 decisions and 10 issues) and an evaluation that scores the live checks against expected answers.

## Try it

Install Precedent on a site where you are a Jira administrator, then load the sample workspace from Jira's app settings. [docs/TESTING.md](docs/TESTING.md) has the install link and a 10-minute walkthrough.

## How it works

A Forge trigger runs on issue create and update. It reads the issue, skips the check if neither the issue text nor the decisions in scope have changed, ranks accepted decisions with a keyword and tag filter, and sends the top 5 to Forge LLM. Claude Haiku 4.5 classifies each pair through a forced tool call, a validator keeps only verdicts whose citation appears in the decision, and Claude Sonnet 4.6 explains each conflict. Results are stored as Jira issue properties, and one indexed property lets the Confluence byline find the issues that reference a decision through JQL.

Everything shown to a person is read as that person, so Jira and Confluence permissions decide what they see. The app has no external egress: all data stays on Atlassian's platform.

More detail:

- [docs/DESIGN.md](docs/DESIGN.md): the design brief
- [GLOSSARY.md](GLOSSARY.md): the vocabulary (Decision, Proposal, Verdict, Check, Lapsed Verdict, Resolution, Supersession)
- [docs/adr/](docs/adr/): why verdicts come from a trigger and not the agent, and why the Teamwork Graph is optional
- [PRIVACY.md](PRIVACY.md) and [TERMS.md](TERMS.md)

## Develop

You need Node 24 (see `.nvmrc`) and an Atlassian developer account. Use the project's own Forge CLI through `npx`.

```bash
npm install
```

```bash
npm test
```

```bash
npm run typecheck
```

```bash
npx forge lint
```

To deploy your own copy, register it under your account first, which gives it a new app id in `manifest.yml`:

```bash
npx forge register
```

```bash
npx forge deploy --non-interactive -e development
```

```bash
npx forge install --non-interactive --site <your-site>.atlassian.net --product jira --environment development
```

Install it on Confluence the same way with `--product confluence`.

The code is organized by feature under `src/`: `check` (the checking pipeline), `resolve` (Resolutions), `supersession`, `agent` (Rovo actions), `byline`, `graph` (Teamwork Graph), `sample` (the sample workspace) and `frontend` (UI Kit views). Unit tests sit next to the code as `*.test.ts` and run with Vitest.

## License

[MIT](LICENSE)
