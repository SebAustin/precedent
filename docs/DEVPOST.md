# Precedent

**Tagline:** Your team's decisions, checked against every new piece of work: quoted, explained, and resolvable in one click.

**Category:** Apps for Software Teams · **Bonus:** Best use of Rovo agents

## Inspiration

Teams keep having the same meeting twice. Someone files a spike to try MongoDB, and weeks in, someone else remembers the team decided against it last spring, for reasons written down in Confluence where nobody looked. The decision exists. It just isn't anywhere near the work.

Architecture decision records are a good habit with one big flaw: they only help if you go and read them. I wanted decisions to come to the work instead, at the moment the work is written down and inside the tools the team already uses.

## What it does

Precedent checks every Jira issue against the decisions your team has already accepted in Confluence, and tells you when the work collides with one.

Decisions stay where they are. A decision is any Confluence page labelled `decision` with a small properties table (Status, Decided on, Deciders), so there's no new tool and nothing to migrate.

Every new or edited issue is checked automatically. Within seconds, the issue's Precedent section shows a verdict for each relevant decision, either Conflicts or Related, and the sidebar carries a lozenge (*1 conflict*, *Resolved*, *1 related*, *Clear*) so you see it without opening anything.

Every alert quotes the decision word for word. If the model can't point to exact words in the decision, the verdict is thrown away. Conflicts also get a short explanation of why the work collides and what the options are.

A conflict can be resolved three ways, and Precedent records who chose which and when:

- Acknowledge: the work will respect the decision, and the issue links to it.
- Not a conflict: dismiss it with a reason, and it's never raised again.
- Propose superseding: sometimes the decision should change. Precedent drafts a Proposed replacement in Confluence and leaves a note on the original. Nothing changes until a person rewrites the draft and sets it to Accepted. Then the old decision is marked Superseded automatically, and the issue's conflict reads "No longer accepted" instead of staying open.

The decision page keeps track too. Its Confluence byline reads *"Precedent · challenged by N issues"*; open it to see which work pushed on that decision and how each case was resolved.

Ask Precedent opens Rovo chat with the Precedent agent. It explains the check (who decided, when, the exact quote) and can find decisions on a topic, re-check an issue, acknowledge a conflict or draft a supersession. Rovo asks you to confirm before anything is written.

Who knows about this? pulls the people who shaped a decision, and their teams, from the Teamwork Graph.

To try it on an empty site, an admin page loads *Lumen Pay*, a fictional fintech team with 7 decisions and 10 issues, plus a live evaluation that re-checks all 10 issues and scores the results against the expected answers. It scored 9 / 10 during development and 8 / 10 in the run you see in the demo video. I'd rather show the misses than hide them.

## How I built it

Precedent is a Forge app written in TypeScript with UI Kit, running in both Jira and Confluence.

The checking pipeline runs in a Forge product trigger on issue create and update:

1. Read the issue's summary and description. Skip the check if neither the text nor the decisions in scope have changed since the last one.
2. Search accepted decisions in the configured Confluence spaces and rank them with a cheap keyword and tag filter, so only the top 5 candidates go to the model.
3. Forge LLM (`claude-haiku-4-5`) classifies each pair with a forced tool call and returns structured verdicts with citations.
4. A validator drops any verdict whose citation isn't actually in the decision text.
5. For conflicts only, `claude-sonnet-4-6` writes the explanation.
6. The result is stored as a Jira issue property, and an app-posted comment announces each new conflict once. If the model call fails, the last completed check stays in place and the panel says the check failed.

Around that pipeline:

- A Rovo agent with four actions (`findPrecedents`, `checkProposal`, `acknowledgeConflict`, `draftSupersession`) that reuse the same functions as the UI. The agent is for conversation and never produces a verdict on its own (ADR 0001).
- Teamwork Graph queries (`confluencePageContributors`, `atlassianUserInTeams`) as optional enrichment that falls back to a plain "not available" message (ADR 0002).
- A Confluence byline powered by a flat issue property exposed to JQL through `jira:entityProperty`, so the "challenged by" query runs as the viewer.
- The status lozenge, through `jira:issueContext` dynamic properties.
- Supersession completion, through a Confluence page trigger that then re-checks the issues that conflicted with the old decision.

I treated security and privacy as design constraints from the start. Everything a user sees is read as that user, so Confluence's own permissions decide which decisions they can see; decisions in spaces they can't read show only as a count. The Jira comment never names the decision, because every issue viewer sees comments. Admin-only actions check both the admin-page context and a live Jira-admin permission. The app has no external egress, so all data stays on Atlassian's platform, and it is eligible for Runs on Atlassian.

The pure logic (decision parsing, ranking, verdict validation, resolution state, lozenge counts, permission filtering) is covered by 162 unit tests, written test-first.

## Challenges I ran into

- Teaching the model the difference between "same words" and "same subject". Early versions flagged anything that shared vocabulary, like "internal", "data" or "service". The fix was in the prompt (ask what the decision governs, then whether the work acts inside that area) plus the citation validator, measured against the 10-issue evaluation each time.
- Making Rovo and my own UI agree. A Rovo agent can't render into the app's panel, so verdicts had to come from a trigger, with the agent layered on top. Rovo's chat also carries the page you opened it from as context, so an issue you name in chat has to win over that context, or the agent answers about the wrong issue.
- Confluence storage format. The editor rewrites table cells with its own attributes, which broke the first version of changing a decision's Status. A regression test built from real page data fixed it.
- Permission edge cases. Showing "1 conflict" to someone who can't read the decision, without leaking its title, took a few iterations before it was both honest and private.
- Testing the Supersession end to end against a live site. Unit tests passed, but recording the demo showed that a Confluence endpoint the trigger used now answers HTTP 410, and that the search index can lag behind a page that was just edited. Both are fixed by reading the page directly.

## Accomplishments that I'm proud of

- Every alert carries a real quote, or it isn't shown. That rule is what makes the alerts worth acting on.
- Supersession is a normal outcome. Precedent gives teams a recorded path to change a decision as well as to respect one.
- The evaluation is part of the product. Anyone can press Run evaluation and see the score, misses included.
- One app connects Jira, Confluence, Rovo and the Teamwork Graph, and I built it solo.

## What I learned

- Requiring a verbatim citation removed more bad answers than any prompt change did.
- AI belongs where its output lands. Triggers produce verdicts and the agent handles conversation; mixing the two would have made both worse.
- Atlassian's permission model does most of the privacy work for you, as long as you read data as the user instead of taking the shortcut of reading it as the app.

## What's next for Precedent

- Decisions from more places: ADR files in Bitbucket or GitHub repositories, and decisions captured in Loom or meeting notes.
- Checks on pull requests, so a conflicting change is caught at review time as well as at planning time.
- A decision health view showing which decisions are challenged most often and may be due for a rethink.
- A Marketplace release, with per-space settings and better cost controls for large decision libraries.

## Built with

Atlassian Forge · TypeScript · UI Kit · Forge LLM (Claude Haiku 4.5, Claude Sonnet 4.6) · Rovo agents and actions · Teamwork Graph · Jira Cloud REST API · Confluence Cloud REST API · Forge triggers · Jira entity properties and JQL · Forge KVS · Vitest

## Links

- Demo video: https://youtu.be/oHj8svcbxR0
- Source (MIT): https://github.com/SebAustin/precedent
- Install link and testing steps: see [TESTING.md](TESTING.md)
