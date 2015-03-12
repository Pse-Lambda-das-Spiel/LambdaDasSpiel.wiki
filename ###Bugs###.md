Wenn an der Behebung eines Bugs gearbeitet wird, dann tragt bitte euren Namen hinter dem jeweiligen Bug ein.
Wenn ein Bug behoben ist, dann bitten mit einem **(done)** kennzeichnen.
Bitte löscht nach der Behebung des Bugs nicht den Eintrag, wir müssen das ja dokumentieren.

- Bei der Maske der Klammerung wird aktuell noch die Maske der Abstraktion angezeigt (Bug muss beim Editormodus liegen, da in der png, json und im Shop alles ordentlich geladen wird)
- Farben sollte man richtig unterscheiden können (wenn schon zwei mal ähnlich, dann die eine Farbe hell und die andere dunkel (hellorange/dunkelorange) **(Robert)**
- Animationen müssen im ReduktionsVC noch eingebunden werden
- Pro Level darf es nur eine bestimmte Menge an Spielementen in der Drag&Drop-Leiste geben
- Es sollen nur die wirklich editierbaren Spielelemente vom Spielfeld entfernbar sein, und zum Entfernen sollen diese auch wirklich zum Rand des Bildschirms gezogen werden
- Mehrmaliges Drücken der Vorwärts- und Rückwärtsschritt-Buttons bei der Reduktion soll nicht zum Absturz führen (Es muss feste Start- und Endzustände für die Terme geben, die nicht weiter rückwärts oder vorwärts reduzierbar sind)
- Return-Button von ReductionsVC nach EditorVC (soll auch für Android Back-Key funktionieren)
- Hint- und Ziel-Dialog sollen mehrzeilige Lambda-Konstellationen anzeigen können
- Der nicht-Standardmodus (Ausgabe-Bestimmung) soll in Editor- und ReduktionsVC richtig angezeigt werden, d.h. im Ziel-Dialog soll die zu reduzierende Anfangskonstellation dargestellt werden, auf dem Feld soll dann das Ergebnis platziert werden. Die zu reduzierende Anfangskonstellation ist im Attribut start des LevelModels gespeichert, das goal Attribut bleibt leer (die App soll damit umgehen können). Im ReduktionsVC soll die Anfangskonstellation reduziert werden und mit dem vorher auf dem Feld platzierten verglichen werden.
- Je nachdem ob es Standardmodus ist oder nicht soll im Zieldialog unter dem Lambdaterm ein für den Spielmodus kennzeichnendes Label angezeigt werden (sowas wie _Was kommt dabei raus ?_ und _Was braucht man dafür?_)
- Falls es in einem Level keinen Hint gibt, dann soll das im Hint-Dialog durch ein Label beschrieben sein
- Beim Drücken auf den Reduktions-Button wird ja geprüft, ob der platzierte Lambdaterm gültig ist, falls nicht, dann soll auch eine Dialog mit entsprechenden Grund erscheinen
- Alle Tutorial-Dialoge sollten möglichst gleich groß sein
- Es soll möglich sein ,den Färbungsdialog durch Drücken irgendeiner Stelle im Spielbildschirm zu verlassen
- Das StatisticModel soll seine Werte erhalten können (durch das Spielen der Level)

