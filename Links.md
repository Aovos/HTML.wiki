|Code‑Element:|Code:|Beschreibung:|
|-|-|-|
|Standard‑Link|`<a href="URL">…</a>`|Erstellt einen klickbaren Link zu einer anderen Webseite|
|Interner Link|`<a href="seite.html">…</a>`|Verlinkt auf eine Datei innerhalb derselben Webseite (Datei muss existieren!)|
| Sprungmarke (Anker) | `id="ziel"` + `<a href="#ziel">…</a>`| Springt zu einem Element mit passender id auf derselben Seite |
|Mail‑Link|`<a href="mailto:adresse@example.com">…</a>`|Öffnet das Standard‑Mailprogramm mit der Adresse|
|Telefon‑Link|`<a href="tel:0123456789">…</a>`|Auf Smartphones anrufbar|

##### (Optionen)
|Attribut|Code|Beschreibung|
|-|-|-|
|Neuer Tab|`<a href="https://example.com" target="_blank" rel="noopener noreferrer">Link</a>`|Öffnet den Link in einem neuen Browser‑Tab|
|Tooltip|`title="Text"`|Zeigt beim Hover einen Hinweistext (Tooltip) an|
|Download|`download`|Erzwingt das Herunterladen der verlinkten Datei|
|Download mit Dateiname|`download="Dateiname.ext"`|Legt einen eigenen Dateinamen für den Download fest|