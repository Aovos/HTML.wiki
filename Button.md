## Button
> Ein Button wird genutzt, um Aktionen auszulösen – z. B. Formulare absenden, Prozesse starten oder benutzerdefinierte Funktionen ausführen.

## Beispiel
```html
<button
  type="submit"
  id="absenden"
  name="absenden"
>
  Absenden
</button>
```

## Attribute

|Code‑Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|button|`<button>`|Definiert einen Button|`<button type="submit">`|
|type|type=""|Button‑Typ: submit, reset oder button|type="submit"|
|id|id=""|Eindeutige ID für Label, CSS, JS|id="absenden"|
|name|name=""|Name des Buttons (wird beim Absenden übertragen)|name="absenden"|
|value|value=""|Wert, der gesendet wird, wenn der Button geklickt wird|value="absenden"|
|disabled|disabled|Deaktiviert, nicht anklickbar|disabled|
|class|class=""|CSS‑Klassen|class="btn-primary"|
|title|title=""|Tooltip‑Text|title="Formular absenden"|
|form|form=""|Ordnet den Button einem anderen Formular zu|form="kontaktForm"|
|formaction|formaction=""|Überschreibt die Formular‑Action für diesen Button|formaction="/senden"|
|formenctype|formenctype=""|Überschreibt enctype für diesen Button|formenctype="multipart/form-data"|
|formmethod|formmethod=""|Überschreibt die HTTP‑Methode|formmethod="post"|
|formnovalidate|formnovalidate|Deaktiviert Validierung für diesen Button|formnovalidate|
|formtarget|formtarget=""|Öffnet Ergebnis in neuem Tab/Fenster|formtarget="_blank"|
