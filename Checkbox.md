## Checkbox
> Eine Checkbox wird genutzt, um einzelne Optionen an‑ oder abzuwählen, oft für Zustimmungen oder Mehrfachauswahl.

## Beispiel
```html
<label for="agb">AGB akzeptieren</label>
<input
  type="checkbox"
  id="agb"
  name="agb"
  value="akzeptiert"
  required
>
```

## Attribute
|Code‑Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|type|type="checkbox"|Definiert das Element als Checkbox|type="checkbox"|
|id|id=""|Eindeutige ID für Label, CSS, JS|id="agb"|
|name|name=""|Name des Formularfelds (wird beim Absenden übertragen)|name="agb"|
|value|value=""|Wert, der gesendet wird, wenn angehakt|value="akzeptiert"|
|checked|checked|Checkbox ist standardmäßig aktiviert|checked|
|required|required|Muss angeklickt werden, bevor das Formular gesendet wird|required|
|disabled|disabled|Deaktiviert, nicht anklickbar|disabled|
|class|class=""|CSS‑Klassen|class="input-check"|
|title|title=""|Tooltip‑Text|title="Bitte bestätigen"|
|form|form=""|Ordnet Checkbox einem anderen Formular zu|form="kontaktForm"|

