**Achtung: Das folgende gilt erst, wenn #58 komplett abgeschlossen ist und alle Datenbank-Einträge nach einem Kriterium geordnet sind! Bei der Momentanen Erfassung bekommt das Feld `Signatur` KEINEN Wert!**
***
Die vorläufige Signatur soll momentan das Wiederfinden von Archivalien und deren Wiedererkennungswert steigern. Sie besteht genrell aus 6 Ziffern, die in der Datenbank als Ziffernfolge eingegeben wird.
In der Datenbank: `ZZZZZZ`
In der visullen Ausgabe und bei der allgemeinen Signatur-Angabe: `ZZ-ZZ-ZZ`

Die Signatur bildet sich wie folgt:
1. Die ersten zwei Ziffern geben an, um welche Werkart (Handschrift, Kopie von Handschrift, Druck) es sich handelt. Jede Werkart hat eine eindeutig zugeschriebene Ziffernfolge:
```
Handschrift ≘ 20
Kopie von Handschrift ≘ 21
Druck ≘ 22
```

2. Die zwei weiter Ziffern geben den momentanen Übergangsstandort im Archiv an. Die Archivalien werden in Kästen die von 1-13 nummieriert sind aufbewahrt. Folgendes Beispiel:
```
Handschrift im Kasten 12: 2012 [visuell: 20-12-]
Druck im Kasten 8: 2208 [visuell: 22-08-]
```

3. Die letzten zwei Ziffern betiteln nummerieren die Werke in einem Kasten. So wird beim Erfassen verschiedener Werke in einem gemeinsamen Kasten mit der letzten Nummer immer angezeit, das wievielte Werk es in einem Kasten ist. Beispiel:
```
3.Erfasste Kopie von Handschrift in Kasten 7: 210703 [visuell: 21-07-03]
20.erfasstes handschriftliches Werk in Kasten 2: 200220 [visuell: 20-02-20]

