## Select
> Ein <select>‑Element wird genutzt, um eine Option aus einer Auswahlliste zu wählen; optional können auch mehrere Optionen auswählbar sein.

## Beispiel
```html
<label for="land">Land auswählen</label>
<select
  id="land"
  name="land"
  required
>
  <option value="">Bitte wählen</option>
  <option value="de">Deutschland</option>
  <option value="at">Österreich</option>
  <option value="ch">Schweiz</option>
</select>
```

## Attribute
|Code‑Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|select|`<select>`|Definiert eine Auswahlliste|`<select name="land">`|
|id|id=""|Eindeutige ID für Label, CSS, JS|id="land"|
|name|name=""|Name des Formularfelds (wird beim Absenden übertragen)|name="land"|
|required|required|Muss ausgewählt werden, bevor das Formular gesendet wird|required|
|disabled|disabled|Deaktiviert, nicht auswählbar|disabled|
|multiple|multiple|Erlaubt Mehrfachauswahl|multiple|
|size|size=""|Anzahl der sichtbaren Optionen ohne Scrollen|size="5"|
|class|class=""|CSS‑Klassen|class="select-field"|
|title|title=""|Tooltip‑Text|title="Bitte Land auswählen"|
|form|form=""|Ordnet das Feld einem anderen Formular zu|form="kontaktForm"|
