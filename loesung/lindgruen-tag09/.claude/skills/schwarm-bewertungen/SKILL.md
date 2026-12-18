---
name: schwarm-bewertungen
description: Schwarm-Muster (Folie 8). Teilt die 30 Herbst-Bewertungen in drei Stapel, startet drei gleiche bewertungs-helfer gleichzeitig, führt ihre JSON-Antworten zusammen und legt die Auswertung zur Freigabe vor. Verwenden in der Plus-Übung („ein Schritt läuft als Schwarm“) oder bei „Bewertungen auswerten“.
---

# Schwarm · Bewertungen Herbst

Diese Sitzung ist der Chef und Zusammenführer. Die Helfer sind drei Aufrufe desselben Subagents `bewertungs-helfer`.

1. `daten/bewertungen-herbst.json` und `feldliste-helfer.md` lesen. Drei Stapel bilden: 1–10, 11–20, 21–30.
2. **Gleichzeitig** dreimal `bewertungs-helfer` starten, je mit Stapelnummer und Bereich. Jede Übergabe ins Protokoll `schwarm/protokoll.md`.
3. Antworten als `schwarm/stapel-1.json` … `stapel-3.json` speichern. Prüfen: gleiche Feldliste, `anzahl` = 10? Sonst einmal nachfragen, dann anhalten. Höchstens zwei Runden.
4. Zusammenführen: Themen über alle Stapel addieren → `schwarm/auswertung-herbst.md` (Lob, Kritik, je „x von 30“, Grundlage: 30 Bewertungen, 3 Helfer).
5. Anhalten: Auswertung zeigen und um **Stichproben** bitten – zwei, drei Bewertungen selbst lesen. Erst dann „freigegeben“ ins Protokoll.
6. `python3 dashboard/bauen.py` ausführen.
