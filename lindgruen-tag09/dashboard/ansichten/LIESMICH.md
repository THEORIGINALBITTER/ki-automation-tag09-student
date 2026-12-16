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
