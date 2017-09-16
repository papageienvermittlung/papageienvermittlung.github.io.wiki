# Papageienvermittlung & Beratung


## Dropbox

Die Links führen direkt zum Ziel. So können die Unterpunkte übersprungen werden.

1. Bei [Dropbox](https://www.dropbox.com) anmelden mit den gesendeten Daten
2. In den Ordner [Apps/papageienvermittlung](https://www.dropbox.com/home/Apps/papageienvermittlung)
    1. Links im Menü auf [Meine Daten](https://www.dropbox.com/home) klicken
    2. Danach in den Ordner [Apps](https://www.dropbox.com/home/Apps) gehen
    3. Nun in den Ordner [papageienvermittlung](https://www.dropbox.com/home/Apps/papageienvermittlung) gehen
3. Die Gesuche als `<NAME>.json` hochladen, wobei der Name keine Rolle spielt
4. Die Bilder ebenfalls in diesen Ordner hochladen

## Gesuche

Hier eine Beispieldatei für einen Gesuch. Nachfolgend wird jeder Eintrag nochmals genauer erklärt.

```js
{
  "type": "abgabe",
  "title": "Beispiel Titel",
  "author": "John Doe",
  "contact": "john.doe@example.com",
  "location": "Köln",
  "date": "7. August",
  "images": ["bild.jpg"],
  "description": "Eine super tolle Beschreibung.\nDiese kann einfache, aber auch doppelte Zeilenumbrüche enthalten.\n\nSo wie diesen hier!"
}
```

## Hilfe

* `<NAME>` heißt, dass anstelle des Namen etwas anderes stehen soll
    * z.B.: `<NAME>.json` wird bei dem Namen "Papagei" zu `Papagei.json`