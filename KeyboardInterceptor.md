## KeyboardInterceptor
**Methoden**
* SetHook: Stellt eine Verbindung zur WML her und setzt den Callback für eingehende Nachrichten

**Variablen**
* WH_KEYBOARD_LL: setzt den Hook für die WML auf Tastatureingaben

**Unmanaged Dll-Imports**
* IntPtr GetModuleHandle:   Gibt den Pointer zum aktuellen Prozess zurück
* IntPtr CallNextHookEx:    Sorgt dafür, dass die Tastatureingaben an den Zielprozess weitergegeben wird (sonst werden alle Tastatureingaben geblockt)
* bool UnhookWindowsHookEx: Schließt die Verbindung zur WML
* IntPtr SetWindowsHookEx:  Öffnet die Verbindung zur WML

## KeyTypedEventArgs (erbt von: EventArgs)
**Eigenschaften**
* VkCode  { get; }: Int-Code für die Taste
* KeyCode { get; }: Key-Code für die Taste