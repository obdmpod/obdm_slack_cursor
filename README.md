# OBDM Slack Cursor

Workspace for **Cursor Cloud Agents** started from Slack (`@Cursor`) for Our Big Dumb Mouth.

GitHub: [obdmpod/obdm_slack_cursor](https://github.com/obdmpod/obdm_slack_cursor)

## Slack

1. In [Cursor Integrations](https://cursor.com/dashboard/integrations), connect Slack and GitHub if they are not already connected.
2. Grant the Cursor GitHub App access to **`obdmpod/obdm_slack_cursor`**.
3. Set this repo as the Slack Cloud Agent **default repository**, or mention `obdm_slack_cursor` in the prompt.
4. Optional: add a routing keyword on the Cloud Agents dashboard (for example `obdm` → this repo).

Mention `@Cursor` in Slack after `main` exists on GitHub. Use `repo=obdmpod/obdm_slack_cursor` or `branch=main` when you need to pin the run.

## Environment

`.cursor/environment.json` is the Cloud Agent machine config. `ports` must be objects (`name` + `port`), never a bare number array.
