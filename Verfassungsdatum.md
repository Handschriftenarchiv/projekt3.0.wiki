Das Feld Verfassungsdatum kann grundsätzlich mehr als ein Datum enthalten, z.B.:
```
ungefähr 1.1.1978
23.12.1807
```

Die Zeichen, welche nicht zum Datum gehören, werden einfach entfernt.

Um zu erkennen, welche Zeichen zum Datum gehören und welche nicht, ist ein einheitliches Format erforderlich; es wird der Reguläre Ausdruck `.*(\d?\d[.-\/]\d?\d[.-\/]\d\d\d\d).*` angewendet. Dieser erlaubt Daten mit und ohne führende Nullen. Die Jahreszahl ist allerdings immer vierstellig anzugeben, da viele Archivalien vor dem 20. bzw. 21 Jh. entstanden sind.

Falls nur Teile eines Datums bekannt sind, ist ein Datum nach dem folgenden Format anzugeben:
```
1999 (nur Jahr bekannt)
12.1870 (Tag unbekannt)
```

Falls das Datum vollständig unbekannt ist, muss das Feld den Wert `NULL` erhalten, sonst wird ein Fehler beim Suchen der Datumsangabe verursacht.