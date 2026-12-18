# Teams und Werkzeuge (Tag 8)

Ein MCP-Server `lindgruen` für alle Abteilungen – jedes Team sieht nur seine Werkzeuge.

| Ordner | Inhalt |
|---|---|
| `mcp/lindgruen_mcp.py` | Der Server (Python, keine Zusatzpakete). Team kommt aus `LINDGRUEN_TEAM`. |
| `daten/` | Übungsdaten (erfunden): Anfragen, Bewertungen, Stellen, Reklamationen |
| `vertrieb/`, `marketing/`, `personal/`, `qm/` | Je Team: `.mcp.json` (Zugang), `.claude/settings.json` (Rechte), `.claude/agents/<team>-agent.md` (Agent), `CLAUDE.md` |

Starten: den Team-Ordner in Claude Code öffnen (Desktop-App, Bereich Code). Beim ersten Mal fragt Claude, ob der Server `lindgruen` genutzt werden darf.
Windows: in `.mcp.json` `python` statt `python3`, falls nötig.

Senden und Veröffentlichen gibt es für kein Team. Ein Mensch gibt frei.
