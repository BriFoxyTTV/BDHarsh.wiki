# Syntax und Sprachelemente

BDHarsh nutzt Einrückung statt geschweifter Blöcke. Das macht die Sprache einfach und sehr lesbar.

## Kommentare

```bdh
// Das ist ein Kommentar
```

## Variablen

```bdh
let title = "BDHarsh"
let enabled = true
let items = ["HTML", "CSS", "BDHarsh"]
```

## Seitenblöcke

```bdh
page "/":
    title = "Meine Seite"
    body = "# Hallo"
    render body
```

Längere Inhalte können mit dreifachen Anführungszeichen über mehrere Zeilen
geschrieben werden. Das eignet sich besonders für HTML und CSS:

```bdh
page "/":
    body = """
        <h2>Peter baut ein Haus.</h2>
        <br>
        Peter ist 67 Jahre alt und hat ein ungewöhnliches Hobby.
        """
    render body
```

## Routenblöcke

```bdh
route "/api/hello":
    return "Hallo"
```

## Bedingungen

```bdh
if enabled:
    echo "Aktiv"
elif not enabled:
    echo "Inaktiv"
else:
    echo "Unbekannt"
```

## Schleifen

```bdh
for item in items:
    echo item
```

## Ausgaben

```bdh
echo "Hallo"
render body
return "Wert"
```

## Regeln zur Einrückung

- Blöcke werden mit 4 Leerzeichen eingerückt.
- Jede neue Ebene braucht eine zusätzliche Einrückung.
- Einrückungsfehler erzeugen einen Parserfehler.
