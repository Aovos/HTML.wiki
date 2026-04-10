## Grundaufbau

```html
<!DOCTYPE html>
<html lang="de">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meine Seite</title>
    <link rel="icon" href="./favicon.ico" />
    <link rel="stylesheet" href="./styles.css" />
    <meta name="description" content="Kurze, präzise Beschreibung der Seite.">
    <meta name="author" content="Dein Name">
  </head>
  <body>
    <!-- Sichtbarer Inhalt -->
  </body>
</html>
```
## Attribute

| Abschnitt | Beschreibung |
|-|-|
|`<!DOCTYPE html>`|Deklaration -> sagt dem Browser, dass das Dokument HTML5 ist|
|`<html lang="de">`|HTML‑Tag -> Webseitesprache: Deutsch (zusätzliche Info)|
| `├── <head>` |Kopfbereich ->  General important behind-the-scenes information (Titel, Metadaten, Favicon, Stylsheet-Link,Zeichensatz, usw.)|
| `│   ├── <meta charset="UTF-8">` | Zeichensatzdefinition (UTF‑8) |
| `│   ├── <meta name="viewport" content="width=device-width, initial-scale=1.0">` | Skalierung für mobilen Geräten |
| `│   ├── <title>` | Titel des Browser‑Tabs |
| `│   ├── <link rel="icon" href="./favicon.ico">` | Favicon der Seite |
| `│   ├── <link rel="stylesheet" href="./styles.css">` | Einbindung der CSS‑Datei |
| `│   ├── <meta name="description" content="…">` | Beschreibung für Suchmaschinen |
| `│   └── <meta name="author" content="…">` | Angabe des Autors |
| `└── <body>` | Sichtbarer Inhaltsbereich |