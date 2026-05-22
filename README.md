# claude-zendesk-read-skill

A custom [Claude Code](https://claude.com/claude-code) skill for read-only access to the Zendesk REST API.

## What it does

- Queries Zendesk for tickets, search results, users, organizations, views, macros, and any other documented GET endpoint.
- Walks related endpoints automatically (`/tickets/{id}` → `/audits` → `/comments` → `/metrics`) when the obvious endpoint doesn't have the answer.
- Returns raw API data verbatim — does not auto-summarize or redact.
- **Read-only.** Refuses any POST / PUT / PATCH / DELETE, even if asked.

## Install

Copy `skills/zendesk-read/SKILL.md` to your user-level skills directory:

```bash
mkdir -p ~/.claude/skills/zendesk-read
cp skills/zendesk-read/SKILL.md ~/.claude/skills/zendesk-read/SKILL.md
```

The skill becomes available in any folder where Claude Code is invoked.

## First use

On the first Zendesk-related question, the skill prompts for three items and saves them to the macOS Keychain:

- `claude-zendesk-subdomain` — e.g. `acme` for `acme.zendesk.com`
- `claude-zendesk-email` — your Zendesk login email
- `claude-zendesk-api-token` — generate at `https://<subdomain>.zendesk.com/admin/apps-integrations/apis/zendesk-api/settings/tokens`

The API token is treated as sensitive and is never printed, logged, or written to files. Subdomain and email are shareable.

## Trigger

- Any Zendesk-related question ("look up ticket 88421", "find users at Acme Corp", "show me open high-priority tickets").
- Or explicit invocation via `/zendesk-read`.

## Credentials management

- **Update one item:** "update my Zendesk token" / "change my subdomain"
- **Switch accounts:** "switch Zendesk account" — overwrites all three Keychain items
- **Forget everything:** "forget my Zendesk credentials" — deletes all three

## Requirements

- macOS (uses `security` for Keychain storage)
- `curl`, `jq` (or `python3` as fallback)
- Claude Code
