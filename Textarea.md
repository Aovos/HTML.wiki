## Textarea

Ein `<textarea>`‑Element erzeugt ein mehrzeiliges Texteingabefeld.

## Beispiel

```html
<textarea
  name="message"
  id="message"
  rows="6"
  cols="50"
  placeholder="Ihre Nachricht..."
  maxlength="500"
  required
  wrap="soft"
  spellcheck="true"
  autocomplete="on"
  autofocus
></textarea>
```

## Attribut-Tabelle (priorisiert)

|Code-Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|Textarea|`<textarea>`|Mehrzeiliges Texteingabefeld|Kommentar, Nachricht|
|name|`name=""`|Name des Formularfelds|`name="message"`|
|id|`id=""`|Eindeutige ID für CSS/JS|`id="comment"`|
|placeholder|`placeholder=""`|Platzhaltertext|`placeholder="Ihre Nachricht..."`|
|required|`required`|Pflichtfeld|`required`|
|minlength|`minlength=""`|Minimale Zeichenanzahl|`minlength="10"`|
|maxlength|`maxlength=""`|Maximale Zeichenanzahl|`maxlength="500"`|
|autocomplete|`autocomplete=""`|Autovervollständigung an/aus|`autocomplete="off"`|
|spellcheck|`spellcheck=""`|Rechtschreibprüfung|`spellcheck="true"`|
|rows|`rows=""`|Anzahl sichtbarer Textzeilen|`rows="5"`|
|cols|`cols=""`|Breite in Zeichen|`cols="40"`|
|wrap|`wrap=""`|Zeilenumbruch: `soft`, `hard`, `off`|`wrap="soft"`|
|autofocus|`autofocus`|Fokus beim Laden setzen|`autofocus`|
|readonly|`readonly`|Nur lesbar|`readonly`|
|disabled|`disabled`|Deaktiviert|`disabled`|
|class|`class=""`|CSS‑Klassen|`class="input-large"`|
|style|`style=""`|Inline‑CSS|`style="resize:none;"`|
|form|`form=""`|Ordnet das Feld einem anderen Formular zu|`form="contactForm"`|
|dirname|`dirname=""`|Sendet Schreibrichtung mit|`dirname="message.dir"`|
|title|`title=""`|Tooltip‑Text|`title="Bitte ausführlich schreiben"`|

