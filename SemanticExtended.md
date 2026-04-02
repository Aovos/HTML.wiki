## ASCII Semantic Schema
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
 │     ├──  <script src="script.js"></script>
 │     │
 │     ├── <!-- Open Graph (OG) -->
 │     ├── <meta property="og:title" content="Mein Wiki – Beispielseite">
 │     ├── <meta property="og:type" content="website">
 │     ├── <meta property="og:url" content="https://deine-domain.de/wiki/beispiel">
 │     └── <meta property="og:image" content="https://deine-domain.de/assets/preview.jpg">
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
| `og:title` | Open‑Graph‑Titel | Der Titel, der in der Vorschau erscheint, wenn die Seite auf Social‑Media geteilt wird |
| `og:type` | Open‑Graph‑Typ | Definiert die Art des Inhalts, z. B. `website` für Seiten oder `article` für Beiträge |
| `og:url` | Open‑Graph‑URL | Die eindeutige, vollständige URL der Seite, die Social‑Media‑Plattformen für die Vorschau verwenden |
| `og:image` | Open‑Graph‑Bild | Das Vorschaubild, das beim Teilen der Seite angezeigt wird; sollte öffentlich erreichbar sein |


## Ebene 2 – Struktur‑Container (ohne eigenen Inhalt)

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<div>` | Allgemeiner Container | Neutrales Block‑Element ohne Semantik, dient zum Strukturieren und Gruppieren verwandter Inhalte, häufig für CSS‑Styling verwendet |
| `<h1>–<h6>` | Überschriften | Strukturieren den Inhalt hierarchisch, bilden die inhaltliche Gliederung |
| `<hr>` | Trennlinie | Trennt Abschnitte optisch und strukturell, ohne eigenen Inhalt |
| `<br>` | Zeilenumbruch | Erzwingt einen Zeilenumbruch, verändert nur die Struktur im Text |

## Ebene 3 – Content‑Elemente (sichtbarer Inhalt & Interaktion)

### Text & Inline‑Elemente

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<p>` | Absatz | Standard‑Fließtext |
| `<a>` | Link | Verweis auf andere Seiten oder Bereiche |
| `<span>` | Inline‑Container | Inline‑Element für Textteile |
| `<strong>` | Wichtige Betonung | Semantische Hervorhebung |
| `<em>` | Betonung | Hervorhebung durch Betonung |
| `<mark>` | Hervorhebung | Markierter Text |
| `<small>` | Kleiner Text | Zusatzinfos |
| `<abbr>` | Abkürzung | Abkürzung mit Erklärung |
| `<time>` | Zeitangabe | Datum/Zeit, maschinenlesbar |


### Medien & Abbildungen

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<img>` | Bild | Sichtbares Bild |
| `<figure>` | Abbildung | Medienblock (Bild, Diagramm, Code, etc.) |
| `<figcaption>` | Bildunterschrift | Beschriftung einer Abbildung |


### Listen

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<ul>` | Unsortierte Liste | Inhaltliche Aufzählung |
| `<ol>` | Sortierte Liste | Nummerierte Aufzählung |
| `<li>` | Listeneintrag | Ein Eintrag in einer Liste |


### Tabellen

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<table>` | Tabelle | Tabellarische Darstellung von Daten |
| `<thead>` | Tabellenkopf | Kopfbereich einer Tabelle |
| `<tbody>` | Tabellenkörper | Hauptdatenbereich |
| `<tfoot>` | Tabellenfuß | Fußbereich |
| `<tr>` | Tabellenzeile | Eine Zeile in einer Tabelle |
| `<th>` | Tabellenkopf‑Zelle | Spaltenüberschrift |
| `<td>` | Tabellenzelle | Inhalt einer Tabelle |


### Code & technische Darstellung

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<pre>` | Vorformatierter Text | Zeigt Text exakt mit Leerzeichen/Zeilenumbrüchen |
| `<code>` | Code‑Inline/Block | Darstellung von Quellcode |
| `<blockquote>` | Zitatblock | Längere Zitate |


### Formulare & Eingaben

| Code | Code‑Element | Beschreibung |
|------|--------------|--------------|
| `<form>` | Formular | Interaktiver Inhalt |
| `<label>` | Beschriftung | Beschriftet Formularfelder |
| `<input>` | Eingabefeld | Benutzerinteraktion |
| `<textarea>` | Mehr