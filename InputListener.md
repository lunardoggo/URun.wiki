## InputListener
**Events**
* OnKeyTyped: Wird aufgerufen, wenn ein Tastendruck von der Konsole erkannt wird

**Methoden**
* Start: Startet die Suche nach Tastatureingaben in der Konsole
* Stop:  Setzt listen auf false und lässt noch ein Zeichen Aufnehmen

**Variablen**
* listen: Gibt an, ob auf Tastatureingaben gewartet werden soll

### KeyTypedEventArgs
Erbt von: **EventArgs**

**Eigenschaften**
* ConsoleKeyInfo: Informationen über den aufgezeichneten Tastendruck