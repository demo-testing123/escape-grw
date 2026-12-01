# Der Weg der Stimme

Escape Room für GRW (Komplexe Leistung). Fünf Säle mit je drei Siegeln:

1. Das Wahllokal: Wahlgrundsätze (Art. 38 GG)
2. Die Hochrechnung: Erst- und Zweitstimme, Sperrklausel, Grundmandatsklausel
3. Die Parteizentrale: Parteien, Funktionen, Parteiverbot (Art. 21 GG)
4. Unter der Kuppel: Verfassungsorgane, wer wählt wen
5. Der Weg des Gesetzes: Gesetzgebungsverfahren, Vermittlungsausschuss, Einspruchsgesetz

Jede richtige Antwort bricht ein Siegel und zeigt eine Ziffer. Die drei Ziffern öffnen den Saal. Am Ausgang ergeben die fünf gesammelten Buchstaben das Lösungswort aus Art. 20 Abs. 2 GG.

**Spielen:** https://demo-testing123.github.io/escape-grw/

Jede Frage hat die Antworten A, B und C. Man klickt sie an oder drückt die Taste A, B oder C. Bei einer falschen Antwort erscheint ein Tipp.

## Fragen ändern

Die Fragen stehen oben im Skript von `index.html` im Array `ROOMS`. Eine Frage sieht so aus:

```js
{ frage: 'Wer wählt den Bundeskanzler?',
  a: 'das Volk direkt',
  b: 'der Bundestag',
  c: 'der Bundesrat',
  richtig: 'b', ziffer: '4',
  tipp: 'Art. 63 GG.',
  quelle: 'Art. 63 GG' },
```

Eine vierte Antwort `d` ist möglich. Wenn du eine `ziffer` änderst, muss der `code` des Saals dazu passen: Er besteht aus den drei Ziffern in der Reihenfolge der Fragen.

Die Lösungen sind im Spiel unter „Lösungen für Lehrkräfte“ zu finden.
