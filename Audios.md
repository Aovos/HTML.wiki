## Video

### Vollständiges Beispiel (Video)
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


### Video – Code‑Elemente & Optionen
|Code‑Element:|Code:|Beschreibung:|
|-|-|-|
|Video einbinden|`<video src="video.mp4" ...></video>`|Bindet ein Video ein|
|Steuerelemente|`controls`|Zeigt Wiedergabe‑Steuerung an|
|Automatisch abspielen|`autoplay`|Startet automatisch (meist nur mit `muted`)|
|Stumm starten|`muted`|Startet ohne Ton (für Autoplay nötig)|
|Wiederholen|`loop`|Spielt nach Ende erneut|
|Vorschaubild|`poster="bild.jpg"`|Zeigt ein Bild vor dem Start|
|Breite/Höhe|`width="640"` / `height="360"`|Legt die Größe fest|

---

## Audio

### Vollständiges Beispiel (Audio)
```html
<audio 
    src="audio.mp3"
    controls
    autoplay
    muted
    loop>
</audio>
```


### Audio – Code‑Elemente & Optionen
|Code‑Element:|Code:|Beschreibung:|
|-|-|-|
|Audio einbinden|`<audio src="audio.mp3" ...></audio>`|Bindet eine Audio‑Datei ein|
|Steuerelemente|`controls`|Zeigt Play/Pause und Lautstärke|
|Automatisch abspielen|`autoplay`|Startet automatisch (oft blockiert)|
|Stumm starten|`muted`|Startet ohne Ton (für Autoplay nötig)|
|Wiederholen|`loop`|Spielt nach Ende erneut|

---


|Code‑Element:|Code:|Beschreibung:|
|-|-|-|
|Video einbinden|`<video src="video.mp4" Optionen></video>`|Bindet ein Video ein|
|Audio einbinden|`<audio src="audio.mp3" Optionen></audio>`|Bindet eine Audio‑Datei ein|

##### Media‑Attribute (Optionen)

|Code‑Element:|Code:|Beschreibung:|
|-|-|-|
|Steuerelemente|`controls`|Zeigt die Wiedergabe‑Steuerung an (Play/Pause, Lautstärke, Zeitlinie)|
|Automatisch abspielen|`autoplay`|Startet Video/Audio automatisch (wird oft blockiert, benötigt meist `muted`)|
|Wiederholen|`loop`|Spielt Video/Audio automatisch von vorne ab|
|Stumm starten|`muted`|Startet ohne Ton (notwendig für Autoplay auf modernen Browsern)|
|Vorschaubild (nur Video)|`poster="bild.jpg"`|Zeigt ein Vorschaubild, bevor das Video startet|