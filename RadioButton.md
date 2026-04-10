## RadioButton
> Ein <radio>‑Button wird genutzt, um genau eine Option aus einer Gruppe auszuwählen; mehrere Buttons gehören über denselben `name`‑Wert zusammen.

## Beispiel
```html
<label for="option-ja">Ja</label>
<input
  type="radio"
  id="option-ja"
  name="auswahl"
  value="ja"
  required
>

<label for="option-nein">Nein</label>
<input
  type="radio"
  id="option-nein"
  name="auswahl"
  value="nein"
  required
>
```
## Attribute
|Code‑Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|type|type="radio"|Definiert das Element als Radio‑Button|type="radio"|
|id|id=""|Eindeutige ID für Label, CSS, JS|id="option-ja"|
|name|name=""|Gruppiert Radio‑Buttons; nur eine Auswahl pro Gruppe|name="auswahl"|
|value|value=""|Wert, der gesendet wird, wenn ausgewählt|value="ja"|
|checked|checked|Radio‑Button ist standardmäßig ausgewählt|checked|
|required|required|Mindestens eine Option der Gruppe muss gewählt werden|required|
|disabled|disabled|Deaktiviert, nicht anklickbar|disabled|
|class|class=""|CSS‑Klassen|class="input-radio"|
|title|title=""|Tooltip‑Text|title="Bitte auswählen"|
|form|form=""|Ordnet das Feld einem anderen Formular zu|form="kontaktForm"|


