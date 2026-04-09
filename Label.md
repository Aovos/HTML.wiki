# Labels
> Ein `<label></label>` ist die Beschriftung eines Formularfeldes. Es sagt dem Nutzer, was er eingeben soll, und sorgt dafür, dass Screenreader und Klick‑Fokus korrekt funktionieren. Labels machen Formulare verständlich und barrierefrei.

## Labels + Inputfelder Grundstruktur

### Variante 1
```html
<label for="id-name">Displayname</label>
<input type="text" id="id-name" name="übertragungsvariable" value="vordefinierterWert">
```
> Das Label wird über das for‑Attribut mit dem Input‑Feld verknüpft. Das id des Inputs muss exakt übereinstimmen. Diese Variante ist die bevorzugte Methode, weil sie einen modularen und flexiblen Aufbau ermöglicht: Label und Input können frei positioniert, unabhängig gestylt und problemlos in komplexe Layouts eingebaut werden. Sie ist ideal für größere Formulare und wird von Screenreadern, Frameworks und Tools zuverlässig unterstützt.

### Variante 2
```html
<label>
  Displayname
  <input type="text" name="übertragungsvariable" value="vordefinierterWert">
</label>
```
> Hier befindet sich das Input‑Feld direkt innerhalb des <label>‑Elements. Die Verbindung entsteht automatisch, ohne for und id, und ein Klick auf die Beschriftung fokussiert das Feld. Diese Variante ist kompakt und benötigt weniger Attribute, eignet sich aber vor allem für einfache oder eng gekoppelte Formularfelder. Sie ist nicht modular aufgebaut, wodurch sie sich weniger flexibel positionieren, stylen und individuell anpassen lässt.

## Atribute
|Code-Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|Label (Beschriftung)| `<label for="id">`| Sichtbarer Text für Benutzer & Screenreader. Beschriftet das Eingabefeld.| `<label for="email">E‑Mail</label>`|
|Verknüpfung Label → Input| `for="id"`| Verbindet Label mit Input über die gleiche `id`. Klick auf Label fokussiert das Feld.| `for="pw"`|
|Art der Eingabe (Input-Typ)|`type="text"`|Bestimmt die Art des Eingabefeldes (Text, Zahl, Passwort, E‑Mail, Datum …)|`type="email"`|
|ID des Eingabefeldes| `id="feld-id"`| Identifiziert das Eingabefeld im HTML. Wichtig für Label, CSS und JavaScript - Nicht relevant für Server‑Übertragung.|`id="email"`|
|Server‑Variablenname| `name="Server-Variable"`|Wichtigstes Formular‑Attribut. Unter diesem Namen wird der Wert(Value) an den Server übertragen.| `name="email"`|
|Value‑Holder (Optional)| `value="..."`| Startwert oder aktueller Wert des Feldes. Wird vom Benutzer überschrieben und beim Absenden zusammen mit `name` übertragen.|`value="info@test.de"`|



## 🎯 1. Zweck eines Labels
- Beschriftet ein Eingabefeld sichtbar.
- Verbessert Barrierefreiheit (Screenreader).
- Klick auf das Label fokussiert das zugehörige Input-Feld.

---

## 🔗 2. Verknüpfung Label → Input

### Variante A: Über `for` + `id` (empfohlen)
```html
<label for="email">E-Mail</label>
<input id="email" type="email" name="email">
