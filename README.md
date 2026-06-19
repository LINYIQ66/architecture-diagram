# 🏗️ Architecture Diagram — AI Agent Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)

Generate professional, dark-themed technical architecture diagrams as standalone HTML files. No external tools, no API keys, no rendering libraries.

## What It Does

Turns *"Draw my microservices architecture"* into a beautiful dark-themed SVG diagram in a self-contained HTML file. Open in any browser — works offline.

- 🎨 Semantic color system (cyan=frontend, emerald=backend, violet=database, amber=cloud)
- 🔤 JetBrains Mono monospace font
- 🌑 Slate-950 background with subtle grid
- 📐 Rounded rectangles, security groups, region boundaries
- 🔗 Standard, dashed, and curved connection arrows
- 📊 Summary info cards below the diagram

## Quick Use

```bash
cp SKILL.md ~/.codex/skills/architecture-diagram/SKILL.md
codex "Draw my AWS microservices architecture with API Gateway, Lambda, DynamoDB"
```

## Color Palette

| Layer | Color |
|-------|-------|
| Frontend | Cyan (#22d3ee) |
| Backend | Emerald (#34d399) |
| Database | Violet (#a78bfa) |
| Cloud/AWS | Amber (#fbbf24) |
| Security | Rose (#fb7185) |
| Message Bus | Orange (#fb923c) |
| External | Slate (#94a3b8) |

## Output

Single self-contained `.html` file — no dependencies, works offline.

## Compatible With

Any AI coding agent: Codex, Claude, KOPI, ChatGPT, etc.

## Credits

Based on [Cocoon-AI/architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) (MIT).

## License

MIT
