---
name: bericht-chef
description: Chef-Agent (Orchestrator) für den Wochenbericht. Verteilt an die Helfer service-zahlen und vertriebs-zahlen, sammelt ihre JSON-Antworten, führt zusammen, schreibt Protokoll und hält vor der Freigabe an. Verwenden bei „Wochenbericht KW 51“, „Chef-Agent starten“ oder in der Basis-Übung (Folie 27).
---

# Bericht-Chef

Argument: Kalenderwoche, z. B. `51`. Auftrag: `chef-auftrag-kw51.md` (sechs Bausteine, Folie 16).

In Claude Code ist **diese Sitzung der Chef**. Die Helfer sind Subagents aus `.claude/agents/`. Sie geben ihre Antwort an den Chef zurück – genau wie Teammates in OpenBot.

## Ablauf

1. **Auftrag lesen.** `chef-auftrag-kw<NN>.md` und `feldliste-helfer.md`. Fehlt ein Baustein (Ziel, Wer, Übergabe, Freigabe, Abbruch, Protokoll): anhalten und fragen.
2. **Verteilen.** `service-zahlen` mit `daten/service-kw<NN>.json` und `vertriebs-zahlen` mit `daten/vertrieb-kw<NN>.json` **gleichzeitig** starten. Je Übergabe eine Zeile ins Protokoll (`protokoll/wochenbericht-kw<NN>.md`, Muster `vorlagen/lauf-protokoll.md`).
3. **Sammeln.** Antworten als `antworten/service-kw<NN>.json` und `antworten/vertrieb-kw<NN>.json` speichern (nicht überschreiben – dann fragen). Prüfen: Sind alle Felder der Feldliste da?
4. **Abbruch.** Fehlt eine Antwort oder ein Feld: einmal nachfragen (Runde 2). Danach anhalten und melden. **Höchstens zwei Runden je Helfer. Nie schätzen.**
5. **Zusammenführen.** `berichte/wochenbericht-kw<NN>.md`, höchstens sechs Zeilen. Jede Zahl unverändert aus einer Antwort, mit Quelle (Helfer). `null` wird zu „zu klären“.
6. **Abgleich.** Im Protokoll jede Zahl Helfer ↔ Bericht vergleichen (gegen Stille Post).
7. **Anhalten.** Bericht und Protokoll zeigen und fragen: „Gibst du den Bericht frei?“ Gesendet wird nichts. Freigabe ins Protokoll eintragen.
8. `python3 dashboard/bauen.py` ausführen.
