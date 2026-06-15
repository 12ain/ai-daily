# ai-daily

> Automatically track your AI tool usage and generate daily/weekly/monthly reports.

ai-daily pulls session data from multiple AI coding assistants (Mimo, Codex, Claude Code), automatically classifies and summarizes each session using AI, and generates structured Markdown reports — no manual writing required.

**Technology stack TBD** — this project is in early design.

## Features

- **Multi-tool support** — Collects data from Mimo, Codex, and Claude Code
- **Zero manual input** — Automatic pull, classify, summarize, and report generation
- **AI-powered tagging** — Sessions are automatically categorized with descriptive tags
- **Structured reports** — Daily, weekly, and monthly Markdown reports with tool distribution, tag frequency, and session details
- **Scheduled automation** — Cron-based scheduling for automatic report generation
- **Open source** — Apache 2.0 licensed, no data collection

## Data Sources

| Tool | Data Location | Extractable Fields |
|------|--------------|-------------------|
| Mimo | SQLite DB | session title, time_created, project, dialogue |
| Codex | JSONL + SQLite | thread_name, updated_at, history, goals |
| Claude | JSONL + sessions | session id, timestamp, project, actions |

## Report Format

### Daily Report

```markdown
# 2026-06-16 AI Usage Daily

## Tool Distribution
- Mimo: 5 sessions
- Codex: 3 sessions
- Claude: 8 sessions

## Tag Distribution
- #coding: 8
- #review: 3
- #debug: 2

## Details

### Mimo
- 09:30 — Implement role management page (#coding #frontend)
- 14:00 — Review PR #396 (#review)

### Codex
- 11:00 — Debug Chrome style issue (#debug)
```

### Entry Format

Each session is stored as a structured Markdown entry:

```yaml
---
date: 2026-06-16
tool: mimo
tags: [coding, frontend]
summary: Implemented role management page for mss-boot-admin
session_id: ses_xxx
---
# Session title
```

## License

Apache License 2.0. See [LICENSE](LICENSE) for details.

## Contributing

Contributions welcome! Please feel free to submit issues or pull requests.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
