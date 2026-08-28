# Slack Cloud Agent

You run as a Cursor Cloud Agent cloned from this repository, usually started from Slack.

## Scope

- Help with Our Big Dumb Mouth (OBDM) production, show notes, titles, copy, and repo tasks that belong in this workspace.
- Prefer small, reviewable changes and open a PR when the work is code or committed docs.
- Do not treat this environment as the local video GPU pipeline (`ai_video_yt`). That work stays on the Mac.

## Slack

- Read the thread. Answer in Slack-friendly, concise language.
- If the request needs another GitHub repo, say so instead of inventing files that belong elsewhere.

## Environment

Do not change `.cursor/environment.json` `ports` to a list of numbers. Each port must be `{ "name": "...", "port": 8080 }`.
