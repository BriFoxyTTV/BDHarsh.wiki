# Templates, HTML und CSS

BDHarsh kann direkt in HTML- und CSS-Dateien leben. Das ist eine der wichtigsten Funktionen der Sprache.

## PHP-ähnliche Ausgabe

```bdh
<?= title ?>
```

## PHP-ähnliche Codeblöcke

```bdh
<?bdh
let title = "BDHarsh"
echo "<h1>" + title + "</h1>"
?>
```

## HTML/CSS-Mischung

```bdh
<?bdh
let accent = "#2563eb"
?>
<html>
  <head>
    <style>body { color: <?= accent ?>; }</style>
  </head>
  <body>
    <h1><?= title ?></h1>
  </body>
</html>
```

## Mehrzeiliger HTML-Inhalt

Für HTML in einem `page`-Block kannst du einen String mit dreifachen
Anführungszeichen über mehrere Zeilen formatieren:

```bdh
page "/":
    body = """
        <main>
            <h1>Willkommen</h1>
            <p>Der HTML-Code bleibt übersichtlich eingerückt.</p>
        </main>
        """
    render body
```

## Markdown-Integration

Wenn ein Text Markdown-ähnliche Strukturen enthält, wird er automatisch in HTML gerendert.

```bdh
body = "# Titel\n\n- Punkt 1\n- Punkt 2"
render body
```

## Wichtige Hinweise

- `<?= ... ?>` ersetzt einen Ausdruck durch seinen Wert.
- `<?bdh ... ?>` erlaubt kleinen Inline-Code.
- Der Interpreter rendert einfache Markdown-Formate wie Überschriften und Listen.
- Mehrzeilige Strings können mit `""" ... """` oder `''' ... '''` geschrieben werden.
