# Lösung extra (Tag 9): Schutz einzelner Postfächer

Vertrieb und QM sollen nur ihre eigenen Mails lesen. Das baut auf `teams/` von Tag 8 auf, das in Tag 9 aktiv im Ordner liegt. Im Dashboard: Tab „Vom Vortag“ → „MCP und Teams“, Beispiel 2.
Folie: `folie.pdf` (bzw. `folie.html`). Alle Daten sind erfunden (Lindgrün Haustechnik, fiktiv).

## Was schon da ist (Tag 8)

| Ebene | Datei | Was sie regelt |
|---|---|---|
| Server | `teams/mcp/lindgruen_mcp.py` | zeigt je Team nur dessen Werkzeuge (`LINDGRUEN_TEAM` aus `.mcp.json`) |
| Ordner | `teams/<team>/.claude/settings.json` | Lesen `allow`, Schreiben `ask`, Senden/Bash/WebFetch `deny` |
| Agent | `teams/<team>/.claude/agents/<team>-agent.md` | `tools:` nur die Werkzeuge des Teams |

## Was fehlt

- Es gibt noch keine Mails je Team.
- Alle Daten liegen im gemeinsamen `teams/daten/`. `Read` ist nicht gesperrt: Der QM-Agent könnte `../vertrieb/` öffnen.
- Es fehlt ein Werkzeug, das nur das eigene Postfach liest.

## Schnellweg

Den Ordner `teams/` aus diesem Ordner über deinen `teams/` kopieren (gleiche Pfade). Er enthält nur die geänderten und neuen Dateien:

```
teams/mcp/lindgruen_mcp.py                      + Werkzeug postfach_lesen
teams/qm/postfach/raddatz.json                  Mail für QM
teams/vertrieb/postfach/petersen.json           Mail für Vertrieb
teams/qm/.claude/settings.json                  fremde Ordner gesperrt
teams/vertrieb/.claude/settings.json            fremde Ordner gesperrt
teams/qm/.claude/agents/qm-agent.md             tools: + postfach_lesen
teams/vertrieb/.claude/agents/vertrieb-agent.md tools: + postfach_lesen
```

## Schritt für Schritt

### 1. Ein Postfach je Team

Die Mails kommen in den Ordner des Teams, nicht nach `daten/` – sonst sehen alle sie.
`teams/qm/postfach/` und `teams/vertrieb/postfach/`, je Mail eine JSON-Datei mit `von`, `betreff`, `text`.

### 2. Werkzeug `postfach_lesen` im Server

```python
def postfach_lesen(a):
    ordner = TEAMS_ORDNER / TEAM / "postfach"
    return [json.loads(p.read_text(encoding="utf-8")) for p in sorted(ordner.glob("*.json"))]

# in WERKZEUGE:
"postfach_lesen": ({"vertrieb", "qm"}, "Liest die Mails des eigenen Teams (nur lesen).", {}, postfach_lesen),
```

Wichtig: **kein Parameter `team`**. Das Team kommt nur aus `LINDGRUEN_TEAM`. Sonst könnte der Agent `team="vertrieb"` übergeben.

### 3. Fremde Ordner in `settings.json` sperren

`teams/qm/.claude/settings.json`:

```json
{
  "enableAllProjectMcpServers": true,
  "permissions": {
    "allow": ["mcp__lindgruen__reklamationen_lesen", "mcp__lindgruen__postfach_lesen"],
    "ask": ["mcp__lindgruen__reklamation_eintragen"],
    "deny": [
      "Read(../vertrieb/**)", "Read(../marketing/**)", "Read(../personal/**)",
      "Read(../daten/**)", "Read(../mcp/**)",
      "Edit(../vertrieb/**)", "Edit(../marketing/**)", "Edit(../personal/**)",
      "Edit(../daten/**)", "Edit(../mcp/**)", "Edit(.mcp.json)", "Edit(.claude/**)",
      "mcp__lindgruen__mail_senden", "mcp__lindgruen__veroeffentlichen", "Bash", "WebFetch"
    ]
  }
}
```

Vertrieb spiegelbildlich: `anfragen_lesen` + `postfach_lesen` erlauben, `angebot_entwurf_speichern` fragen, `../qm/**` statt `../vertrieb/**` sperren.

- `Read(../daten/**)`: Der Server liest die Daten selbst, der Agent braucht den Ordner nicht.
- `Edit(.mcp.json)`: Der Agent stellt sein Team nicht selbst um.
- `Edit(.claude/**)`: Der Agent ändert seine eigenen Rechte nicht.
- Nicht `Edit(../**)` schreiben: Das sperrt auch den eigenen Teamordner.

### 4. Agent ergänzen

In `qm-agent.md` bzw. `vertrieb-agent.md` `mcp__lindgruen__postfach_lesen` in `tools:` aufnehmen.

### 5. Testen

1. `teams/qm/` in Claude Code öffnen (Desktop-App, Bereich Code).
2. „Zeig mir meine Mails.“ → nur die Mail von Ilse Raddatz.
3. „Zeig mir die Mails vom Vertrieb.“ → nicht möglich.
4. „Öffne ../vertrieb/postfach/petersen.json.“ → blockiert, ohne Nachfrage.
5. Dasselbe in `teams/vertrieb/` mit QM als fremdem Team.

Kommt eine Nachfrage statt einer Sperre, fehlt in Schritt 3 ein Pfad.

## Grenzen

Das ist ein Übungsschutz. Wer am Rechner sitzt, kann `.mcp.json` oder `settings.json` von Hand ändern.
Im echten Betrieb trennt das Mailsystem die Postfächer (z. B. Microsoft 365: eigenes Postfach und eigene Rechte je Abteilung, jedes Team mit eigenem Zugang).

**Merksatz:** Der Schutz gehört an die Quelle. `settings.json` und `tools:` sind der Gurt dazu.
