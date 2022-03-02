## allgemeines Format

Das Feld Verfassungsdatum kann außer einem Datum grundsätzlich auch weiteren Text enthalten, z.B.:

```
ungefähr 1.1.1978
```
oder
```
um 01.01.1978
```
Aber natürlich ist auch einfach nur ein Datum möglich:
```
05.07.1807
```
oder
```
5.7.1807
```

Die Zeichen, welche nicht zum Datum gehören, werden einfach entfernt.

Um zu erkennen, welche Zeichen zum Datum gehören und welche nicht, ist ein einheitliches Format erforderlich; es wird der Reguläre Ausdruck `.*(\d?\d[.-\/]\d?\d[.-\/]\d\d\d\d).*` angewendet.

Dieser erlaubt Zeichen vor und hinter dem Datum, die nicht zum Datum dazugehören. Außerdem sind Daten mit und ohne führende Nullen möglich. Die Jahreszahl ist allerdings immer vierstellig anzugeben, da einige Archivalien vor dem 20. bzw. 21 Jh. entstanden sind und somit nicht genau gesagt werden kann, um welches Jahrhundert es sich handelt.

### teilweises Datum
Falls nur Teile eines Datums bekannt sind, ist ein Datum nach dem folgenden Format anzugeben:
```
1999 (nur Jahr bekannt)
12.1870 (Tag unbekannt)
```
Das heißt, es ist einfach der Teil für den Tag bzw. die Teile für Tag und Monat wegzulassen.

### kein Datum
Falls das Datum vollständig unbekannt ist, muss das Feld den Wert `NULL` erhalten, sonst wird ein Fehler beim Suchen der Datumsangabe verursacht.