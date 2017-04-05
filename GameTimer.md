### GameTimer
**Events**
* OnGameCycleFinished: wird aufgerufen, sobald der aktuelle GameCycle durchgelaufen ist
* OnGameCycleStarted:  wird aufgerufen, sobald der aktuelle GameCycle beginnt
* OnGameStarted:       wird aufgerufen, sobald der GameTimer gestartet wird
* OnGameStopped:       wird aufgerufen, sobald der GameTimer beendet wird und der letzte GameCycle durchgelaufen ist

**Methoden**
* Start: Startet die Spielschleife
* Stop:  Setzt RunGameCycle auf false und lässt den letzten GameCycle durchlaufen, bevor die Schleife beendet wird

**Eigenschaften**
* RunGameCycle:    Gibt zurück, oder setzt, ob der nächste GameCycle durchlaufen soll
* GameCycleLength: Setzt den Wert für cycleLength oder gibt diesen zurück

**Variablen**
* cycleLength: Gibt die Länge in Millisekunden an, die beim ausführen eines GameCycles gewartet werden soll
   * kann später für Schwierigkeitsgrade eingesetzt werden