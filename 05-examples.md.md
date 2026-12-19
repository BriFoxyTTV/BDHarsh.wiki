# Beispiele

## Einfache Seite

```bdh
page "/":
    title = "BDHarsh"
    body = "# Hallo"
    render body
```

## API-Route

```bdh
route "/api/time":
    return "12:00"
```

## HTML mit Template-Tags

```bdh
<?bdh
let title = "Hallo"
?>
<html>
  <body>
    <h1><?= title ?></h1>
  </body>
</html>
```

## Server-Demo

Die vollständige Demo enthält ein responsives Layout mit HTML und CSS in einem
mehrzeiligen String sowie eine Backend-Route:

```bash
python bdharsh.py serve examples/server_demo.bdh
```

Rufe [http://127.0.0.1:8000](http://127.0.0.1:8000) auf. Wenn du die Datei
änderst, speichere sie und lade die Seite im Browser neu. Die Route
[`/api/hello`](http://127.0.0.1:8000/api/hello) zeigt das Backend-Beispiel.
