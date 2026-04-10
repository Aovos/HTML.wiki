# Textfield
> Ein `<input>`‑Element erzeugt ein einzeiliges Texteingabefeld für kurze, frei eingegebene Informationen.

## Text-Types

##### Nur Buchstaben
```html
  <label for="only-letters">Nur Buchstaben (a–z, A–Z)</label>
  <input id="only-letters" type="text" pattern="[A-Za-z]+" 
         title="Nur Buchstaben erlaubt">
```

##### Nur Zahlen
```html
  <label for="only-numbers">Nur Zahlen (0–9)</label>
  <input id="only-numbers" type="text" pattern="[0-9]+" 
         title="Nur Zahlen erlaubt">
```

##### Deutsche Postleitzahl
```html
  <label for="plz">Deutsche Postleitzahl (5 Ziffern)</label>
  <input id="plz" type="text" pattern="^[0-9]{5}$" 
         title="Bitte eine 5-stellige PLZ eingeben">
```

##### Benutzername
```html
  <label for="username">Benutzername (3–16 Zeichen, nur Buchstaben und Zahlen)</label>
  <input id="username" type="text" pattern="^[A-Za-z0-9]{3,16}$" 
         title="3–16 Zeichen, nur Buchstaben und Zahlen">
```

## Spezielle Text-Types
##### Passwort
```html
  <label for="password">Passwort</label>
  <input id="password" type="password"
         pattern="^(?=.*[A-Z])(?=.*[0-9]).{8,}$"
         title="Mindestens 8 Zeichen, ein Großbuchstabe und eine Zahl">
```

##### Telefonnummer
```html
  <label for="phone">Telefonnummer</label>
  <input id="phone" type="tel">
```

##### E-Mail
```html
  <label for="email">E-Mail</label>
  <input id="email" type="email">
```

##### URL
```html
  <label for="url">Webadresse</label>
  <input id="url" type="url">
```

##### Number
```html
  <label for="number">Zahlenwert</label>
  <input id="number" type="number">
```

##### Date
```html
  <label for="date">Datum</label>
  <input id="date" type="date">
```

##### Time
```html
  <label for="time">Uhrzeit</label>
  <input id="time" type="time">
```

##### Datetime
```html
  <label for="datetime">Datum & Uhrzeit</label>
  <input id="datetime" type="datetime-local">
```

## Atribute
|Code-Element|Code|Beschreibung|Beispiel|
|-|-|-|-|
|placeholder|`placeholder="Text"`|Platzhaltertext im Eingabefeld|`<input placeholder="Name eingeben">`|
|required|`required`|Eingabe ist verpflichtend|`<input required>`|
|readonly|`readonly`|Wert kann angezeigt, aber nicht verändert werden|`<input readonly value="Fix">`|
|disabled|`disabled`|Feld ist deaktiviert und nicht nutzbar|`<input disabled>`|
|min|`min="0"`|Mindestwert für number/date/time|`<input type="number" min="0">`|
|max|`max="100"`|Maximalwert|`<input type="number" max="100">`|
|step|`step="1"`|Schrittweite (z. B. ganze Zahlen)|`<input type="number" step="1">`|
|pattern|`pattern="[A-Za-z]+"`|RegEx‑Validierung für Eingaben|`<input pattern="[0-9]+">`|
|maxlength|`maxlength="16"`|Maximale Zeichenanzahl|`<input maxlength="16">`|
|minlength|`minlength="3"`|Minimale Zeichenanzahl|`<input minlength="3">`|
|autocomplete|`autocomplete="on/off"`|Browser‑Autovervollständigung steuern|`<input autocomplete="off">`|
|inputmode|`inputmode="numeric"`|Steuert Tastaturtyp auf mobilen Geräten|`<input inputmode="numeric">`|
|name|`name="feldname"`|Name des Formularfelds (für Backend wichtig)|`<input name="username">`|
|value|`value="Text"`|Vorgefüllter Standardwert|`<input value="Max">`|
|size|`size="20"`|Breite des Eingabefelds in Zeichen|`<input size="20">`|
|list|`list="vorschlaege"`|Verknüpft eine datalist für Vorschläge|`<input list="vorschlaege">`|
