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
* `type`: Der Typ des Gesucht. Hier gibt es folgende 3 Möglichkeiten: `abgabe`, `gesucht`, `entflogen`
* `title`: Der Titel des Gesucht. Dieser wird kurz unter dem Bild angezeigt und komplett wenn man auf das Bild klickt.
* `author`: Der Autor des Gesuchs, also z.B. der Besitzer des Papageis.
* `contact`: Der Kontakt zum Autor. Hier kann eine Email (`john.doe@example.com`) stehen oder ein Link, z.B. eines Facebook nutzers `https://www.facebook.com/John.Doe.2`
* `location`: Der Ort, z.B. `Köln`, `12345 Stadt`, oder irgendetwas anderes ;D
* `date`: Das Datum des Gesuches, z.B. `7. August`
* `images`: Der Name des Bildes in dem Dropbox Ordner, z.B. `bild.jpg`. **Achtung:** Dieser muss in eckingen Klammern stehen, z.B. `["bild.jpsg"]`, aber die Klammern dürfen nicht in Anführungszeichen stehen.
    * (erweitert, zukünftige Funktion): Bei mehreren Bildern alle Bilder mit Komma getrennt in die eckigen Klammern eintragen, z.B. `["bild1.jpg", "bild2.png", "bild3.jpg"]`
* `description`: Die Beschreibung des Gesuchs, die angezeigt wird, wenn man auf "Mehr Lesen" oder das Bild klickt. Auch diese muss in einer Zeile stehen. Man kann aber Zeilenumbrüche mit `\n` machen. Also z.B. `hallo\ndu`.


## Hilfe

* `<NAME>` heißt, dass anstelle des Namen etwas anderes stehen soll
    * z.B.: `<NAME>.json` wird bei dem Namen "Papagei" zu `Papagei.json`
* Warum wird mein Gesuch nicht angezeigt?
    * Überprüfe ob die Anführungszeichen korrekt gesetzt sind.
    * Überprüfe ob die Kommata hinter jeder Zeile (außer der letzten) stehen.