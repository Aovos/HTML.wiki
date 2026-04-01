> Alle eingebundenen Dateien (Bilder, Videos, Audio, CSS, JS, interne Links, Downloads …) verwenden dasselbe Pfadsystem.

### (ASCII) Vollständig logische Projektstruktur (mit höheren Ebenen)
```
Dokumente/
└── Code/
    └── HTML-Projekte/
        └── ProjektX/
            ├── index.html
            ├── assets/
            │   ├── css/
            │   │   └── style.css
            │   ├── js/
            │   │   └── script.js
            │   ├── img/
            │   │   ├── logo.png
            │   │   └── header/
            │   │       └── banner.jpg
            │   ├── fonts/
            │   │   └── roboto.woff2
            │   └── media/
            │       ├── video.mp4
            │       └── audio.mp3
            ├── content/
            │   ├── artikel1.html
            │   └── artikel2.html
            └── downloads/
                ├── dokument.pdf
                └── daten.zip

```

|Code‑Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|Aktueller Ordner|`./`|Verweist auf den aktuellen Ordner (kann weggelassen werden)|`bild.jpg`|
|Eine Ebene höher|`../datei.txt`|Greift auf eine Datei im übergeordneten Ordner zu|`../datei.txt`|
|Zwei Ebenen höher|`../../datei.pdf`|Greift auf eine Datei zwei Ordner höher zu|`../../datei.pdf`|
|Drei Ebenen höher|`../../../datei.mp4`|Greift auf eine Datei drei Ordner höher zu|`../../../datei.mp4`|
|Datei im aktuellen Ordner|`bild.jpg`|Lädt eine Datei aus dem selben Ordner|`bild.jpg`|
|Eine Ebene tiefer|`unterordner/datei.png`|Greift auf Datei im Unterordner zu|`unterordner/datei.png`|
|Zwei Ebenen tiefer|`unterordner/unterordner/datei.png`|Greift auf Datei im Unterunterordner zu|`unterordner/datei.png`|
|Absolute URL|`https://example.com/...`|Externer Pfad zu Bild/Video/Datei|`https://example.com/logo.png`|