# Testing Precedent

Precedent checks Jira work against the decisions your team has recorded in Confluence and flags conflicts, quoting the decision. These steps take about 10 minutes on an empty site.

## 1. Install

1. Use a site where you are a Jira administrator and can create Confluence spaces, with Jira and Confluence on the same site. Rovo must be enabled to try the agent (step 5).
2. Open the install link and install Precedent on both Jira and Confluence:
   **[Install Precedent](https://developer.atlassian.com/console/install/3fb3cd0d-3fb4-4fd2-bd56-bbe0cf1beda6?signature=AYABeL5vxiZecOC%2FDihSL6d0BEMAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBqvjD2ujm8ChhCpQwX2g7zgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDJSrKIp3A1sLnCGnyAIBEIA7z%2Fehto35rdwT4BBX2l5s%2FPhEBsBrrDYZlnK1W8QJUahDpJKxNH9qPN5jIxI8NrYxMYuMgnuK2IqngAQAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHpDMZLIVNqgbir%2FBdrie3cAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMqUA8NBJYHuR8Wj3tAgEQgDvkUQAltRP5wN0O7AbQA8%2BqdDGAhKuJJl%2BGlch0g4uGl7mOioxU2hpJYGI9wCM1fjt4%2FePgzB2P4jeLPwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASY%2FoR6QpNudKR4q5tvqccUAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAwYtKjdTMI6nhLvXbICARCAO995mnR2xqRQAepeal8g6wnb5pIb2%2Fjb3ORJmZ6E1%2F%2FOahXl1xGEIaMQa9l3a2Vx9EJoi4vedmPDrmCHAgAAAAAMAAAQAAAAAAAAAAAAAAAAAD3P0iJIkCuAe4%2BDtgSxGAn%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKmwuUB8VZT0h7n6eaQsHXvYeg2sJX%2BESMix%2Bws%2BQjq%2BxWK%2Bvzf%2BVxnOk5UEf%2F6KB3Y5z%2BAQEsAzlrsqFrvmRhQt8E%3D&product=confluence&product=jira)**
3. The first time you open any Precedent view, it asks you to **Allow access**. Precedent reads Jira and Confluence as you, so it only shows decisions you're allowed to read.

## 2. Load the Sample Workspace (one click)

1. In Jira, go to **Settings (⚙) → Apps → Precedent** (under *Apps* in the left menu).
2. Click **Load sample workspace**. In about a minute it creates:
   - a Confluence space **Lumen Pay Decisions** (key `LUMENPAY`) with 7 decision pages labelled `decision`;
   - a Jira project **Lumen Pay Platform** (key `LUMENPAY`) with 10 issues to check against them.

   Wait until it shows **Loaded** and **19 of 19 items**. If your site already has a space or project with key `LUMENPAY`, the loader stops and tells you, and leaves it untouched.
3. Optional: click **Run evaluation**. It re-checks all 10 issues live and compares the results with the expected answers. Our runs have scored 8 or 9 out of 10, because the model's answers vary a little between runs. In the 9 / 10 runs the miss was LUMENPAY-6, which should be Related to "No production deploys on Friday afternoons" but comes back clear. One run costs a few cents of LLM usage.

## 3. See a conflict (the core flow)

1. Open **LUMENPAY-1 "Spike: store ledger events in MongoDB"**.
2. In the right sidebar, expand **Precedent**. The card says **Conflicts with an accepted decision**, links to "Postgres for all transactional data", and quotes it word for word: *"We will not adopt MongoDB…"*. Precedent only shows an alert when it can quote the decision.
3. Try the three ways to resolve it:
   - **Acknowledge**: the work will respect the decision. The card turns green, and the issue gets a web link to the decision.
   - **Not a conflict**: dismiss it with a reason. It is never raised again for this issue/decision pair.
   - **Propose superseding**: the decision should change. Precedent drafts a Proposed replacement decision in Confluence and comments on the original. To complete it, open the draft (the card links to it), replace the statement that starts with "DRAFT", and set the Status cell to **Accepted**. Precedent then marks the original Superseded, and the issue's card reads **No longer accepted**. A draft whose statement still starts with "DRAFT" can't complete a Supersession, so a placeholder never becomes a decision.
4. **Who knows about this?** lists the decision's contributors and their teams from the Teamwork Graph. Teamwork Graph is in preview. On sites without it, the card says *"Teamwork Graph is not available on this site"* and nothing else is affected.

## 4. Catch a conflict live

1. Create an issue in **Lumen Pay Platform**, for example:
   - Summary: `Back up customer profiles to a US bucket`
   - Description: `Nightly copy of the customer profile table to an S3 bucket in us-east-1 for disaster recovery.`
2. Open it and wait 10 to 20 seconds, then reload. A Precedent comment appears and the sidebar shows a red **1 conflict** against "Customer PII stays in the EU region". Editing an issue's summary or description re-checks it, and so does **Check again** in the Precedent section.

## 5. Ask the Rovo agent

On any LUMENPAY issue, expand Precedent and click **Ask Precedent**. This opens Rovo chat with the Precedent agent, which explains the check with the deciders, date and quote. You can also open the agent from Rovo and ask, for example, *"Is LUMENPAY-2 consistent with our decisions?"*, *"What did we decide about APIs?"* or *"Check LUMENPAY-1 again."* Rovo asks you to confirm before the agent records anything, such as acknowledging a conflict or drafting a supersession.

## 6. The decision remembers

Open the Confluence page **Postgres for all transactional data**. The byline shows **Precedent · challenged by N issues**. Click it to see the Jira work that conflicted with this decision, grouped by how it was resolved.

## Good to know

- Jira shows the lozenge next to "Precedent" (*1 conflict*, *Resolved*, *1 related*, *Clear*) once the section has been opened on that issue. Before that, only the label shows.
- The Jira comment never names the decision. Titles and quotes appear only in the Precedent section, filtered by your Confluence permissions, and decisions in spaces you can't read appear only as a count.
- Precedent reads only Confluence pages labelled `decision` in the spaces chosen under **Decision Spaces** on the admin page. With nothing chosen, it uses the Sample Workspace space.
- If a check fails (for example, the model doesn't answer), the panel keeps the last completed check and says so. **Check again** retries.
- To clean up, click **Remove** on the admin page to delete the sample space and project.
