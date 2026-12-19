# Lokaler Server und Routing

BDHarsh kann nicht nur Dateien ausführen, sondern auch eine einfache lokale Web-App hosten.

## Starten des Servers

```bash
python bdharsh.py serve examples/server_demo.bdh
```

Öffne anschließend [http://127.0.0.1:8000](http://127.0.0.1:8000) im Browser.
Optional kannst du Host und Port angeben:

```bash
python bdharsh.py serve examples/server_demo.bdh --host 127.0.0.1 --port 8000
```

Beende den Server mit `Strg+C`.

## Routing

- `page "/"` wird unter `/` ausgeliefert.
- `route "/api/hello"` wird unter `/api/hello` ausgeliefert.
- Route-Rückgaben können Strings, JSON-Objekte oder Listen sein.

## Mehrzeiliges HTML

```bdh
page "/":
    title = "Meine Seite"
    body = """
        <main>
            <h1>Hallo</h1>
            <p>HTML darf über mehrere Zeilen verteilt sein.</p>
        </main>
        """
    render body

route "/api/hello":
    return "Hallo vom Backend"
```

Die komplette gestaltete Beispielseite findest du in
[`examples/server_demo.bdh`](../examples/server_demo.bdh).

## Verhalten des Servers

- Seiten werden als `text/html` gesendet.
- JSON-Returnwerte werden als `application/json` gesendet.
- Strings ohne HTML werden als `text/plain` gesendet.
- Die Hauptdatei wird bei jedem Request neu eingelesen und ausgeführt.
- Nach Änderungen speichern und die Browserseite neu laden; ein Neustart des
  Serverprozesses ist dafür nicht nötig.
