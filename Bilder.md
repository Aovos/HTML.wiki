```html
<figure>
  <img 
    src="github-logo.svg" 
    alt="GitHub Logo"
    width="200"
  >
  <figcaption>Das GitHub‑Logo, wie es seit 2013 verwendet wird.</figcaption>
</figure>
```


|Code‑Element:|Code:|Beschreibung:|Beispiel:|
|-|-|-|-|
|Bild + Bildunterschrift|`<figure>...<figcaption>...</figcaption></figure>`|`<figure>` gruppiert ein Bild (oder anderes Medium) als eigenständiges Element. `<figcaption>` liefert die dazugehörige Bildunterschrift.|(siehe Beispiel oben)|
|Bild einfügen|`<img src="bild.jpg" alt="Beschreibung">`|Zeigt ein Bild an. `src` = Pfad zur Datei, `alt` = Beschreibung für Screenreader & SEO|<img src="https://upload.wikimedia.org/wikipedia/commons/9/91/Octicons-mark-github.svg" alt="GitHub">|
|Bildbreite setzen|`<img src="bild.jpg" width="300">`|Legt die sichtbare Breite des Bildes fest (in Pixeln oder %) |<img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" width="300">|
|Bildhöhe setzen|`<img src="bild.jpg" height="200">`|Legt die sichtbare Höhe des Bildes fest|<img src="https://upload.wikimedia.org/wikipedia/commons/4/4a/Debian-OpenLogo.svg" alt="Debian Logo">|
|Bildgrößen frei skalieren|`<img src="bild.jpg" width="300" height="200">`|Breite & Höhe gleichzeitig setzen (Achtung: verzerrt das Bild!)|<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Archlinux-logo-standard-version.svg/1920px-Archlinux-logo-standard-version.svg.png" width="300" height="200" alt="Arch Linux Logo">|