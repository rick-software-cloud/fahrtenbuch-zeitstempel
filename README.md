# Fahrtenbuch: tägliche Gesamt-Prüfsummen der Hinterlegung

Dieses Repository veröffentlicht einmal täglich eine Gesamt-Prüfsumme über alle Prüfsummen, die die App
„Fahrtenbuch - Fahrten & Belege“ (Rick.Software) an diesem Tag beim Anbieter hinterlegt hat.

## Wozu

Die App hinterlegt bei ausführlicher Erfassung jede neue Prüfsumme ihres Änderungsprotokolls mit Zeitpunkt auf dem
Server sync.ricksoftware.de. Damit auch der Anbieter keine Hinterlegung unbemerkt nachträglich einfügen oder ändern
kann, wird die Gesamt-Prüfsumme jedes Tages hier veröffentlicht. Die Versionsgeschichte von Git und GitHub hält fest,
wann jede Zeile hinzukam. Eine bereits veröffentlichte Zeile wird nie geändert.

Beschreibung des Verfahrens: https://ricksoftware.de/fahrtenbuch/arbeitsweise/
Abfrage einer einzelnen Prüfsumme: https://ricksoftware.de/fahrtenbuch/pruefen/

## Inhalt

`JJJJ/tageswurzeln.txt`, eine Zeile je Tag (UTC):

```
<Tag> <Gesamt-Prüfsumme, SHA-256 hex> <Anzahl der Hinterlegungen>
```

Es stehen hier keine personenbezogenen Daten, keine Kennungen und keine einzelnen Prüfsummen.

## Berechnung

Blätter: für jede Hinterlegung des Tages (sortiert nach Empfangszeit, Kennung, Prüfsumme)
`SHA-256(0x00 || "<Kennung>;<Prüfsumme>;<Empfangszeit in Millisekunden>")`.
Knoten: `SHA-256(0x01 || links || rechts)`; bei ungerader Anzahl wandert das letzte Element unverändert eine Ebene höher.
Ohne Hinterlegungen: SHA-256 der leeren Zeichenfolge. Der Programmcode ist `hinterlegung.py` des Sync-Dienstes.

Kontakt: support.fahrtenbuch@ricksoftware.de
