# Chaski Workspace

This repository contains documentation for the Chaski assistant workspace, its operating guidance, three custom skill definitions, and screenshots documenting connection and integration flows.

## Workspace Documents

- `AGENTS.md` describes privacy boundaries, approval requirements, and operating rules.
- `IDENTITY.md` records the assistant identity configuration.
- `SOUL.md` describes behavior, communication style, and decision principles.
- `USER.md` contains user-specific context and preferences; treat it as private.
- `TOOLS.md` documents configured services, channels, and defaults.
- `notes.md` records setup notes and integration validation.
- `SKILLS_DESIGN.md` describes the intended inputs and outputs for the custom skills.

## Custom Skills

- `skills-design/daily-ops-briefing/` defines a daily briefing combining calendar events, tasks, and priority email, delivered through Telegram.
- `skills-design/github-weekly-digest/` defines a read-only summary of recent GitHub repository activity, with delivery through Telegram and/or Google Docs.
- `skills-design/smart-doc-drafter/` defines drafting support for technical documents and formal communications using the configured document and email services.

## Integration Evidence

- `01-telegram-conectado.png` shows Telegram connection status.
- `02-zapier-mcp.png` shows the Zapier MCP app configuration.
- `03-chat-telegram-google-docs.jpeg` shows a Telegram interaction involving Google Docs.
- `04-chat-telegram-evento-calendar.jpeg` shows a Telegram interaction involving Google Calendar.
- `05-evento-calendar.png` shows a Google Calendar view.
- `06-documento-google-docs.png` shows a Google Docs document view.

Review screenshots for private account, infrastructure, message, schedule, or document details before sharing them outside the intended audience.