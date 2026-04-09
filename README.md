---
# Newsroom Inbox Triage — Claude Code (24/7)

Hourly inbox triage for newsrooms using a Claude Code remote trigger on a cloud cron. Runs 24/7 — no dependency on the computer being awake or Claude Desktop being open. Same classification logic and Slack output as the Desktop Cowork version.

**Prerequisite:** Claude Code CLI installed and authenticated.

---

## Setup

### 1. Set your Slack webhook URL

Open `schedule.json` and replace `YOUR_SLACK_WEBHOOK_URL` with your Slack incoming webhook URL. This is the same webhook used in the Cowork version (Article 1).

### 2. Confirm Gmail MCP is configured

The remote trigger uses the same Gmail MCP as Claude Desktop. Confirm it is listed in your Claude Code MCP config before deploying.

To check:

```bash
claude mcp list
```

You should see `gmail` in the output.

### 3. Deploy the scheduled remote trigger

```bash
claude schedule create --config schedule.json
```

This registers the cron with Claude Code's remote trigger infrastructure. The task will run every hour at :00, regardless of whether your machine is on.

### 4. Verify the first run

After the first scheduled run, check:
- Slack triage channel received a digest message
- Any urgent emails in the past hour have the "Urgent" Gmail label

To trigger a manual test run before the first cron fires:

```bash
claude schedule run newsroom-inbox-triage
```

### 5. Monitor and manage

List your scheduled tasks:
```bash
claude schedule list
```

Pause the task:
```bash
claude schedule pause newsroom-inbox-triage
```

Delete the task:
```bash
claude schedule delete newsroom-inbox-triage
```

---

## Key difference from the Cowork version

| | Cowork (Article 1) | Claude Code (This) |
|---|---|---|
| Runs when | Computer awake + Desktop open | Always, 24/7 |
| Setup | Paste prompt into Desktop UI | Deploy via CLI |
| Config | Inline in the Cowork UI | `schedule.json` |
| Env variables | Inline in prompt | `schedule.json` env block |

---

## Files

| File | Purpose |
|---|---|
| `prompt.md` | The triage prompt — same as the Cowork version |
| `schedule.json` | Remote trigger cron config |
| `README.md` | This file |

---
