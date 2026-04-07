```html
<!-- PDF einbetten -->
<embed
    src="datei.pdf"
    type="application/pdf"
    width="400"
    height="200">
```
```html
<!-- SVG einbetten -->
<embed
    src="grafik.svg"
    type="image/svg+xml"
    width="400"
    height="200">
```
> Externe Inhalte einbetten -> Bindet externe Inhalte wie Webseiten, YouTube‑Videos, Karten oder Tools ein.

|Code‑Element|Code|Beschreibung|
|------------|----|------------|
|Breite setzen|`width="600"`|Legt die Breite des eingebetteten Mediums fest (Pixel oder %)|
|Höhe setzen|`height="400"`|Legt die Höhe des eingebetteten Mediums fest (Pixel oder %)|
|Dateiquelle|`src="datei.pdf"`|Pfad zur einzubettenden Datei (z. B. PDF, SVG, HTML‑Snippet, JSON)|
|MIME‑Typ angeben|`type="application/pdf"`|Definiert den Dateityp, damit der Browser weiß, wie der Inhalt dargestellt werden soll|
|Darstellung beeinflussen|*(über MIME‑Typ)*|Der Browser entscheidet anhand des MIME‑Typs, wie der Inhalt angezeigt wird|
|Kein Fallback möglich|*(keine Option)*|`<embed>` zeigt bei Fehlern keinen Alternativinhalt an (anders als `<object>`)|


##### Weitere `MIME` Typen
|Code‑Element|Code|Beschreibung|
|------------|----|------------|
|PDF einbetten|`type="application/pdf"`|Standard‑MIME‑Typ für PDF‑Dokumente|
|SVG einbetten|`type="image/svg+xml"`|Vektor‑Grafiken, skalierbar ohne Qualitätsverlust|
|PNG einbetten|`type="image/png"`|Rastergrafik, wird direkt angezeigt|
|JPEG einbetten|`type="image/jpeg"`|Rastergrafik, weit verbreitet|
|GIF einbetten|`type="image/gif"`|Animierte oder statische GIF‑Grafiken|
|WebP einbetten|`type="image/webp"`|Moderne Bildkompression, Browser‑abhängig|
|HTML‑Snippet einbetten|`type="text/html"`|Kleine HTML‑Fragmente (kein komplettes Dokument)|
|Plain‑Text einbetten|`type="text/plain"`|Zeigt reine Textdateien an|
|JSON anzeigen|`type="application/json"`|Zeigt JSON‑Daten im Browser an|
|XML anzeigen|`type="application/xml"`|Zeigt XML‑Strukturen an|
|CSV anzeigen|`type="text/csv"`|Tabellen‑/Datenformat, wird als Text angezeigt|

