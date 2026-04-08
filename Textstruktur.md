|Code‑Element:|Code:|Beschreibung:|Beispiel:|
|-|-|-|-|
|Absatz|`<p>...</p>`|Einfacher Text Abssatz -> (z.B. als würde man in Word einfach drauf los tippen)|<p>Mein Text</p>|
|Code-Block|`<pre><code>...</code></pre>`|Code-Block -> mehrzeiliger Inhaltsbereich, der sich vom restlichen Text absetzt.|<pre><code>Code-Block</code></pre>|
|Textfeld (statisch)|`<pre>...</pre>`|Ein statisches Textfeld -> Text wird genau so abgebildet|<pre>Statisches    Text f e l d</pre>|
|Zeilenumbruch|`...<br>`|Text geht über mehrere Zeilen (bleibt aber ein Absatz)|Zeile 1<br>Zeile 2<br>Zeile 3|
|Trennlinie|`<hr>`|Fügt eine horizontale Trennlinie hinzu|<hr>|
|Unordered List|`<ul><li>Eintrag</li></ul>`|Aufzählung - ohne Reihenfolge (Bulletlist)|<ul><li>Milch</li><li>Brot</li><li>Waschmittel</li></ul>|
|Ordered List|`<ol><li>...</li><li>...</li></ol>`|Geordnete Liste - Aufzählung|<ol><li>Schritt</li><li>Schritt</li><li>Schritt</li></ol>|
|Definition List|`<dl><dt>...</dt><dd>...</dd></dl>`|dt=Definition Term      dd=Definitions Beschreibung (beide müssen angegeben werden|<dl><dt>RAID ausgeschrieben?</dt><dd>Redundant Array of Independent Disks</dd></dl>|
|Blockquote|`<blockquote cite="URL">...</blockquote>`|Längeres, eingerücktes Zitat als Block; `cite` = Quelle (URL, maschinenlesbar)|<blockquote cite="https://example.com/artikel">Ein längeres Zitat.</blockquote>|
|Inline‑Quote|`<q cite="URL">...</q>`|Kurzes Zitat im laufenden Text; `cite` = Quelle (URL, maschinenlesbar)|Er sagte: <q cite="https://example.com/dialog">Ich komme später</q>.|
|Abkürzungen|`<abbr title="...">...</abbr>`|Markiert eine Abkürzung oder ein Akronym; `title` enthält die ausgeschriebene Bedeutung (Tooltip, semantische Info)|Ein <abbr title="Central Processing Unit">CPU</abbr>-Kern führt Befehle seriell aus.|
|Adresse|`<address>...</address>`|Semantisches Element für Kontaktinformationen (Name, Anschrift, Telefon, E‑Mail); wird oft kursiv dargestellt|<address>Max Mustermann<br>Musterstraße 12<br>74821 Mosbach<br>Tel: <a href="tel:01234567890">01234 567890</a><br><a href="mailto:max@example.com">max@example.com</a></address>|
|Zeit/Datum|`<time datetime="...">...</time>`|Semantisches Element für Datum, Uhrzeit oder Dauer. `datetime` MUSS im ISO‑8601‑Format angegeben werden:<br>- Datum: `YYYY-MM-DD`<br>- Uhrzeit: `HH:MM` oder `HH:MM:SS`<br>- Datum+Zeit: `YYYY-MM-DDTHH:MM`<br>- Zeitzone: `+HH:MM` oder `Z`<br>- Dauer: `PnYnMnDTnHnMnS` |<time datetime="2026-04-08T14:30:00+02:00">8. April 2026, 14:30 Uhr (MESZ)</time>|