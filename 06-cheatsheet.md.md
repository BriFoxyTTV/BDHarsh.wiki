# Kurzreferenz

## Grundsyntax

- `//` Kommentar
- `let name = value`
- `if condition:`
- `elif condition:`
- `else:`
- `for item in items:`
- `echo value`
- `render value`
- `return value`

## Blöcke

- `page "/path":`
- `route "/api/path":`

## Mehrzeilige Inhalte

```bdh
body = """
    <h1>Überschrift</h1>
    <p>Text auf einer neuen Zeile</p>
    """
```

## Templates

- `<?= expr ?>`
- `<?bdh ... ?>`

## Server

- `python bdharsh.py serve file.bdh`
- `--host 127.0.0.1`
- `--port 8000`
- Änderungen speichern und die Browserseite neu laden; kein Server-Neustart nötig.
