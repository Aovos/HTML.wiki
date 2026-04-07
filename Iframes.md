```html
<iframe
    width="400"
    height="200"
    src="https://www.youtube.com/embed/u43gJJrVa1I?si=BoDW_puFsy8OEr_Z"
    title="Professional Cloud Architect Certification Course – Pass the Exam! (YouTube video)"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen
    loading="lazy"
    frameborder="0">
</iframe>
```

> Externe Inhalte einbetten -> Bindet externe Inhalte wie Webseiten, YouTube‑Videos, Karten oder Tools ein.

|Code‑Element|Code|Beschreibung|
|-|-|-|
|Breite setzen|`width="600"`|Legt die Breite des iframe‑Inhalts fest (Pixel oder %)|
|Höhe setzen|`height="400"`|Legt die Höhe fest (Pixel oder %)|
|Externe Inhalte laden|`src="URL"`|Lädt eine externe Webseite, ein Video, eine Karte oder ein Tool in das iframe|
|HTML direkt einbetten|`srcdoc="HTML-Code"`|Betten eigenen HTML‑Code direkt im iframe ein (z. B. für Demos, Sandbox‑Tests oder dynamisch generierte Inhalte)|
|Rahmen deaktivieren|`frameborder="0"`|iframe‑Rahmen -> "0" bedeudet kein Rahmen|
|Vollbild erlauben|`allowfullscreen` |Erlaubt Vollbildmodus für den eingebetteten Inhalt|
|Sicherheits‑/Zugriffsrechte|`allow="..."`|Aktiviert Funktionen wie `autoplay`, `clipboard-write`, `encrypted-media` usw.|
|Ladeverhalten |`loading="lazy"`|Lädt das iframe erst, wenn es sichtbar wird (Performance‑Optimierung)|