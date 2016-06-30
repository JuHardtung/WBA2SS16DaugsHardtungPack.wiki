##Ablauf einer Abfrage
####1. server.js   
Beim Start importiert die `server.js` benötigte Module und konfiguriert sie entsprechend ihrer späteren Verwendung. Es werden unter anderen, eigene Regeln für den express-validator bestimmt, der Redis-Client gestartet und die `router.js` in die Express-App eingebunden.

####2. router.js 
In der `router.js` werden die Controller eingebunden und die Routen der Funktionen deklariert. Wird nun auf eine der Routen zugegriffen, wird die zugehörige Funktion, falls vorhanden, aufgerufen. So ist auf der Route '/cart/mail' nur die HTTP-Methode 'PATCH' verfügbar und ruft die Funktion `.updateMail` im AuthController auf. Hierbei ist es wichtig, dass das zum Request gehörige Objekt über den Router weiter an den Controller gegeben wird.

####3. Controller
Nachdem der Router die Anfrage auf die Funktionen verwiesen hat, finden hier die Datenverarbeitung und Zugriffe auf die Datenbank statt. Je nach Art der Funktionen werden ein oder mehrere Zugriffe auf die Redis-Datenbank durchgeführt. Egal ob eine Funktion im Controller erfolgreich ausgeführt wurde oder ein Fehler aufgetreten ist, die Funktionen geben immer eine JSON-Object als Antwort zurück.