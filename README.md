# HandoffIQ

An intelligent agent handoff skill for the Freshworks platform that replaces raw transcript dumps with structured, context-aware handoffs.

## What it does

HandoffIQ sits as a middleware layer between AI agents and human teams, providing:

1. **Trigger Engine** - Evaluates 6 signals every conversation turn (confidence, sentiment, loop detection, domain drift, escalation, stake level) to determine when to hand off
2. **Routing Engine** - Routes based on what the conversation revealed, not the original ticket category
3. **Context Packager** - Produces a structured 200-500 token handoff packet instead of dumping 10,000+ token raw transcripts
4. **Voice Briefing** - ElevenLabs-powered audio brief delivered to the human agent before they connect

## Live Demo

The interactive prototype demonstrates three real-world scenarios:
- **Workspace Lockout** - Domain drift from billing to infrastructure
- **Refund Failure** - Loop detection on repeated failed actions
- **API Outage** - Extreme stake with production revenue loss

## Tech Stack

- Single-file HTML/CSS/JS (no build step, no dependencies)
- Be Vietnam Pro typography
- CSS-only animations
- ElevenLabs Conversational AI (voice briefing layer)
- Freshworks Agent Studio + MCP integration

## Deploy

This is a static site. Deploy to Vercel, Netlify, or any static host:

```
vercel deploy
```

Or simply open `index.html` in any browser.

## Submission

- [Full Submission (Written Doc + Video)](https://drive.google.com/drive/folders/1NO5IXaPxVir74r-5zlovi7HxCeQihvZh?usp=sharing)
