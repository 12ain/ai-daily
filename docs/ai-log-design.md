# AI Tool Usage Log Design

## Goal

Automatically track daily usage of AI tools (Mimo, Codex, Claude Code) and generate daily/weekly/monthly reports in Markdown format. No manual writing required.

## Architecture

```
Data Sources
├── Mimo DB (~/.local/share/mimocode/mimocode.db)
├── Codex (~/.codex/session_index.jsonl, history.jsonl, goals_1.sqlite)
└── Claude (~/.claude/history.jsonl, session files)
         ↓
ai-log CLI (Python)
├── pull — fetch data from all tools
├── summarize — AI auto-classify + tag each session
└── report — generate daily/weekly/monthly reports
         ↓
Output: ~/ai-log/
├── daily/YYYY-MM-DD.md
├── weekly/YYYY-Www.md
├── monthly/YYYY-MM.md
├── tags.yaml
└── entries/ (individual session records)
```

## Data Sources

| Tool | Data Location | Extractable Fields |
|------|--------------|-------------------|
| Mimo | SQLite DB | session title, time_created, project, parts (dialogue) |
| Codex | JSONL + SQLite | thread_name, updated_at, history, goal status |
| Claude | JSONL + sessions | session id, timestamp, project, display/action |

## Processing Pipeline

1. **Pull**: Query each tool's data store, normalize to unified format
2. **Summarize**: Send title + brief context to Claude for auto-tagging and one-line summary
3. **Store**: Save structured entries to `~/ai-log/entries/`
4. **Report**: Aggregate entries into daily/weekly/monthly Markdown reports

## Storage Format

Each session entry (`entries/YYYY-MM-DD-HHMMSS-{tool}-{id}.md`):
```yaml
---
date: 2026-06-16
tool: mimo
tags: [coding, frontend]
summary: Implemented role management page for mss-boot-admin
session_id: ses_xxx
---
# Title from session
```

Daily report (`daily/2026-06-16.md`):
- Tool distribution (count per tool)
- Tag distribution (count per tag)
- Details grouped by tool with timestamps and tags

## Usage

```bash
ai-log pull --all          # Fetch data from all tools
ai-log summarize           # AI classify and tag all entries
ai-log report --day 2026-06-16  # Generate daily report
ai-log report --week 2026-W24  # Generate weekly report
```

## Automation

Use Claude Code CronCreate for scheduled reports:
- Daily at 01:00 — generate yesterday's daily report
- Weekly on Monday at 01:00 — generate last week's report
- Monthly on 1st at 01:00 — generate last month's report

## Design Decisions

- **Markdown output**: Lightweight, searchable, compatible with any note-taking app
- **AI auto-tagging**: Full session content sent to Claude for accurate classification; tags are free-form, not hardcoded
- **No manual input**: Everything is pulled and processed automatically
- **Separation of concerns**: Pull → Summarize → Report are separate steps, allowing manual intervention between steps if needed
