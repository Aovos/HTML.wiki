### Variante 1 – Video mit direktem `src`‑Attribut
```html
<video 
    src="video.mp4"
    controls
    autoplay
    muted
    loop
    poster="vorschaubild.jpg"
    width="640"
    height="360">
</video>
```
### Variante 2 – Video mit `<source>`‑Tags für mehrere Formate
```html
<video 
    controls
    autoplay
    muted
    loop
    poster="vorschaubild.jpg"
    width="640"
    height="360">

    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">

</video>
```


|Code‑Element:|Code:|Beschreibung:|
|-|-|-|
|Video einbinden|`<video src="video.mp4" ...></video>`|Bindet ein Video ein|
| Videoquelle über `<source>` | `<source src="video.mp4" type="video/mp4">`<br>`<source src="video.webm" type="video/webm">` | Alternative und flexiblere Methode, um Videoquellen anzugeben. Ermöglicht mehrere Formate, MIME‑Types und Fallbacks. Wird **innerhalb** des `<video>`‑Tags platziert. |
|Steuerelemente|`controls`|Zeigt Wiedergabe‑Steuerung an|
|Automatisch abspielen|`autoplay`|Startet automatisch (meist nur mit `muted`)|
|Stumm starten|`muted`|Startet ohne Ton (für Autoplay nötig)|
|Wiederholen|`loop`|Spielt nach Ende erneut|
|Vorschaubild|`poster="bild.jpg"`|Zeigt ein Bild vor dem Start|
|Breite/Höhe|`width="640"` / `height="360"`|Legt die Größe fest|
