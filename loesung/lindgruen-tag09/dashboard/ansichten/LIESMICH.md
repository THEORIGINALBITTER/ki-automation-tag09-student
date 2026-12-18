# Tageseigene Ansichten

Jede Datei `NN-name.html` hier wird von `bauen.py` in das Dashboard eingefügt
(zwischen „Lernpfad“ und „Selbsttest“; „Folien“ steht hinten neben dem Ordnersystem), sortiert nach Dateiname.

Aufbau einer Ansicht – genau so:

```html
<section class="ansicht" id="eindeutige-id" data-titel="Text im Menü" hidden>
  <h2>Überschrift</h2>
  <p>…</p>
</section>
```

Erlaubte Bausteine aus dem Master-CSS: `.karte`, `.rahmen`, `.paar`, `.raster`,
`.zahlen`, `.merksatz`, `.schaubild` + `.kasten` (`.weiter`, `.regel`, `.notfall`),
`details/summary`, `table`, `pre`, `em` (Akzentfarbe), `.leise`, `.marke`.
Keine eigenen Farben, keine externen Schriften oder Skripte.
Eigenes JavaScript nur, wenn nötig, als `<script>` innerhalb der Section.

## Vom Vortag

Ansichten des Vortags gehören nicht hierher, sondern nach `dashboard/vom-vortag/`
(`python3 master/vortag-uebernehmen.py NN --ansichten rollen,mcp`). `bauen.py` fasst sie
in einem Tab „Vom Vortag“ zusammen – mit Unter-Knöpfen und Link zum Vortag.
Ihre `id` darf heute nicht noch einmal vorkommen. „heute“ im Text auf „Tag NN“ umschreiben.
