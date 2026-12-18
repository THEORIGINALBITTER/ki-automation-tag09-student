# Feldliste der Helfer (Tag 9)

Jeder Helfer antwortet dem Chef **nur mit JSON nach dieser Feldliste**. Was fehlt, ist `null`. Nichts schätzen.
Gleiche Feldliste = der Chef kann sicher zusammenführen und zählen (Folie 8, Folie 14).

## Service-Zahlen → `antworten/service-kw51.json`

| Feld | Inhalt |
|---|---|
| `auftraege` | Anzahl aller Aufträge der Woche |
| `erledigt` | Anzahl mit Status `erledigt` |
| `verschoben` | Liste der Auftragsnummern mit Status `verschoben` |
| `reklamationen` | Anzahl der Aufträge mit Art `Reklamation` |
| `reklamationen_offen` | Liste der Reklamationen, die nicht erledigt sind |

## Vertriebs-Zahlen → `antworten/vertrieb-kw51.json`

| Feld | Inhalt |
|---|---|
| `vorgaenge` | Anzahl aller Vorgänge der Woche |
| `angenommen` | Anzahl mit Status `angenommen` |
| `angebote_gesendet` | Anzahl mit Status `angebot_gesendet` |
| `angaben_fehlen` | Liste der Vorgänge, bei denen eine Angabe `null` ist |

## Bewertungs-Helfer im Schwarm → `schwarm/stapel-<n>.json`

| Feld | Inhalt |
|---|---|
| `stapel` | Nummer des Stapels (1, 2 oder 3) |
| `von_bis` | erste und letzte Bewertungsnummer, z. B. `[1, 10]` |
| `anzahl` | Anzahl gelesener Bewertungen |
| `lob` | Objekt Thema → Anzahl, z. B. `{"pünktlich und sauber": 5}` |
| `kritik` | Objekt Thema → Anzahl, z. B. `{"Rückruf dauert": 5}` |

Themen-Wörter für alle drei Helfer gleich: Lob `pünktlich und sauber`, `freundlich` · Kritik `Rückruf dauert`, `Rechnung unklar`. Passt nichts: `sonstiges`.
