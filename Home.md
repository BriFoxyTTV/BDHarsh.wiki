# BDHarsh Wiki

Willkommen bei BDHarsh – einer einfachen, Python-ähnlichen Sprache für Webseiten, APIs und Inhalte mit `.bdh`-Dateien.

Diese Dokumentation erklärt die Grundidee, die Syntax und die neue Web-Engine.

## Inhaltsverzeichnis

- [Über BDHarsh](01-overview.md)
- [Syntax und Sprachelemente](02-syntax.md)
- [Templates, HTML und CSS](03-templates.md)
- [Lokaler Server und Routing](04-server.md)
- [Beispiele](05-examples.md)
- [Kurzreferenz](06-cheatsheet.md)

## Schnellstart

```bash
python bdharsh.py examples/hello.bdh
python bdharsh.py serve examples/server_demo.bdh --port 8000
```

Der lokale Server lädt die `.bdh`-Datei bei jedem Request neu. Nach Änderungen
musst du nur speichern und die Seite im Browser neu laden.

## Ziele der Sprache

- Einfach wie Python
- Möglichst gut lesbar
- HTML, CSS und Markdown direkt nutzbar
- Frontend- und Backend-Logik in einer Datei
- Keine unnötigen Syntaxregeln
