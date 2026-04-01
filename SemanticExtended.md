### ASCII Semantic Schema
```html
<!DOCTYPE html>
<html lang="de">
 ├── <head>
 │     ├── <meta charset="UTF-8">
 │     ├── <meta name="viewport" content="width=device-width, initial-scale=1.0">
 │     ├── <title>...</title>
 │     ├── <meta name="description" content="...">
 │     ├── <meta name="author" content="...">
 │     ├── <link rel="icon" href="...">
 │     ├── <link rel="stylesheet" href="style.css">
 │     └── <script src="script.js"></script>
 │
 └── <body>
       ├── <header>
       │     ├── <div class="logo">...</div>
       │     └── <nav>
       │           └── <ul>
       │                 ├── <li><a href="#">Home</a></li>
       │                 ├── <li><a href="#">Über uns</a></li>
       │                 └── <li><a href="#">Kontakt</a></li>
       │
       ├── <main>
       │     ├── <section id="intro">
       │     │     ├── <h1>...</h1>
       │     │     ├── <p>...</p>
       │     │     └── <img src="bild.jpg" alt="...">
       │     │
       │     ├── <section id="content">
       │     │     ├── <h2>...</h2>
       │     │     ├── <p>...</p>
       │     │     ├── <ul>
       │     │     │     ├── <li>...</li>
       │     │     │     └── <li>...</li>
       │     │     └── <figure>
       │     │           ├── <img src="..." alt="...">
       │     │           └── <figcaption>...</figcaption>
       │     │
       │     ├── <article>
       │     │     ├── <header>
       │     │     │     └── <h2>Artikel‑Titel</h2>
       │     │     ├── <p>Artikeltext...</p>
       │     │     ├── <blockquote>Zitat...</blockquote>
       │     │     ├── <pre><code>Code‑Beispiel</code></pre>
       │     │     └── <footer>
       │     │           └── <small>Datum...</small>
       │     │
       │     ├── <section id="data">
       │     │     ├── <h2>Tabelle</h2>
       │     │     └── <table>
       │     │           ├── <thead>
       │     │           │     └── <tr>
       │     │           │           ├── <th>...</th>
       │     │           │           └── <th>...</th>
       │     │           ├── <tbody>
       │     │           │     ├── <tr>
       │     │           │     │     ├── <td>...</td>
       │     │           │     │     └── <td>...</td>
       │     │           │     └── <tr>
       │     │           │           ├── <td>...</td>
       │     │           │           └── <td>...</td>
       │     │           └── <tfoot>
       │     │                 └── <tr>
       │     │                       └── <td colspan="2">...</td>
       │     │
       │     └── <section id="form">
       │           ├── <h2>Kontaktformular</h2>
       │           └── <form>
       │                 ├── <label for="name">Name</label>
       │                 ├── <input id="name" type="text">
       │                 ├── <label for="msg">Nachricht</label>
       │                 ├── <textarea id="msg"></textarea>
       │                 ├── <select>
       │                 │     ├── <option>...</option>
       │                 │     └── <option>...</option>
       │                 └── <button type="submit">Senden</button>
       │
       ├── <aside>
       │     ├── <section>
       │     │     └── <h3>Sidebar‑Titel</h3>
       │     ├── <details>
       │     │     ├── <summary>Mehr anzeigen</summary>
       │     │     └── <p>Zusatzinfo...</p>
       │     └── <ul>
       │           ├── <li>...</li>
       │           └── <li>...</li>
       │
       └── <footer>
             ├── <p>© 2026 ...</p>
             ├── <nav>
             │     ├── <a href="#">Impressum</a>
             │     └── <a href="#">Datenschutz</a>
             └── <script>console.log("Footer Script")</script>
```

## Ebene 1 – Grund‑Semantik (Seitenstruktur)

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<header>` | Kopfbereich | Enthält Einleitungselemente wie Logo, Titel oder Navigation |
| `<nav>` | Navigation | Bereich für Menülinks oder andere Navigationsstrukturen |
| `<main>` | Hauptinhalt | Der zentrale Inhaltsbereich der Seite (nur einmal erlaubt) |
| `<section>` | Abschnitt | Thematisch zusammengehöriger Bereich |
| `<article>` | Artikel | Eigenständiger Inhalt, der auch isoliert Sinn ergibt |
| `<aside>` | Nebeninhalt | Ergänzende Infos, Sidebar, Werbung, Zusatzlinks |
| `<footer>` | Fußbereich | Abschlussbereich mit Infos wie Copyright, Links, Kontakt |


## Ebene 2 – Struktur‑Elemente (organisieren Inhalte)

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<div>` | Allgemeiner Container | Neutrales Block‑Element ohne eigene Semantik, für Layout/Wrapper |
| `<h1>–<h6>` | Überschriften | Titelhierarchie, `<h1>` ist die wichtigste |
| `<ul>` | Unsortierte Liste | Strukturierende Liste (Navigation, Inhaltsblöcke) |
| `<ol>` | Sortierte Liste | Nummerierte Liste |
| `<li>` | Listeneintrag | Ein Element innerhalb einer Liste |
| `<figure>` | Abbildung | Gruppiert Medien wie Bilder oder Diagramme |
| `<figcaption>` | Bildunterschrift | Beschriftung zu einer Abbildung |
| `<blockquote>` | Zitatblock | Markiert längere Zitate |
| `<pre>` | Vorformatierter Text | Zeigt Text exakt mit Leerzeichen/Zeilenumbrüchen |
| `<code>` | Code‑Inline/Block | Markiert Quellcode oder Befehle |
| `<details>` | Ausklappbereich | Zusammenklappbare Zusatzinfos |
| `<summary>` | Zusammenfassung | Titelzeile eines `<details>`‑Blocks |
| `<table>` | Tabelle | Struktur für tabellarische Daten |
| `<thead>` | Tabellenkopf | Kopfbereich einer Tabelle |
| `<tbody>` | Tabellenkörper | Hauptdatenbereich |
| `<tfoot>` | Tabellenfuß | Fußbereich, z. B. Summen |
| `<tr>` | Tabellenzeile | Eine Zeile in einer Tabelle |
| `<th>` | Tabellenkopf‑Zelle | Überschrift einer Spalte |
| `<td>` | Tabellenzelle | Normale Tabellenzelle |
| `<hr>` | Trennlinie | Thematische Trennung von Abschnitten |
| `<br>` | Zeilenumbruch | Erzwingt einen manuellen Zeilenumbruch |
| `<address>` | Kontaktinfo | Semantischer Block für Kontaktangaben |

> **Hinweis:** Listen können sowohl Struktur als auch Content sein.


## Ebene 3 – Content‑Elemente (sichtbarer Inhalt & Interaktion)

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<p>` | Absatz | Standard‑Fließtext |
| `<img>` | Bild | Bindet ein Bild ein, benötigt `src` und `alt` |
| `<small>` | Kleiner Text | Für weniger wichtige Zusatzinfos |
| `<a>` | Link | Verweis auf andere Seiten oder Bereiche |
| `<span>` | Inline‑Container | Neutrales Inline‑Element |
| `<strong>` | Wichtige Betonung | Semantisch starke Hervorhebung |
| `<em>` | Betonung | Hervorhebung durch Betonung |
| `<mark>` | Hervorhebung | Markierter Text |
| `<abbr>` | Abkürzung | Mit optionalem `title` für Erklärung |
| `<time>` | Zeitangabe | Für Datum/Zeit, maschinenlesbar |
| `<form>` | Formular | Container für Eingabefelder |
| `<label>` | Beschriftung | Verknüpft Text mit einem Formularfeld |
| `<input>` | Eingabefeld | Einfache Benutzereingabe (Text, Checkbox, etc.) |
| `<textarea>` | Mehrzeiliges Eingabefeld | Für längere Texteingaben |
| `<select>` | Auswahlfeld | Dropdown‑Liste |
| `<option>` | Auswahloption | Ein Eintrag in einem Dropdown |
| `<button>` | Button | Auslöse‑Element, z. B. zum Absenden |
| `<fieldset>` | Formular‑Gruppe | Gruppiert Formularfelder |
| `<legend>` | Gruppen‑Titel | Titel eines `<fieldset>` |
| `<script>` | Skript | Bindet JavaScript ein oder enthält Inline‑JS |
