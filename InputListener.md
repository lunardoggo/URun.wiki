## InputListener
**Events**
* OnKeyDown: Wird aufgerufen, solange ein Tastendruck von der Konsole erkannt wird
* OnKeyUp:   Wird aufgerufen, wenn eine Taste losgelassen wurde

**Methoden**
* Start:          Startet die Suche nach Tastatureingaben in der Konsole
* Stop:           Setzt listen auf false und lässt noch ein Zeichen Aufnehmen
* ProcessMessage: Callback für eingehende WML-Nachrichten

**Variablen**
* hookId:     Gibt den Pointer zur aktuellen hookId an
* WM_KEYDOWN: lParam-Wert für gedrückte Taste
* WM_KEYUP:   lParam-Wert für losgelassene Taste