# Boo Skills

Custom Hermes Agent skills for Matt's setup.

## Skills

- **twitter** — X/Twitter access via x-cli and cookie-based MCP auth
- **bootrainer** — Gym coaching using Obsidian notes  
- **boohome** — Home intelligence service control & preferences

## Installation

Clone and copy to `~/.hermes/skills/`:

```bash
git clone https://github.com/boobutler/boo-skills.git
cp -r boo-skills/skills/* ~/.hermes/skills/
```

## Notes

Skills with machine-specific paths (`boohome`) are included but contain
references to local paths — adapt to your own setup.
