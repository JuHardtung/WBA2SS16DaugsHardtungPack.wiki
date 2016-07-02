##Ablauf

####1. client.js
Ebenso wie in der `server.js` werden hier die Module importiert und  konfiguriert. Es wird ebenfalls auf die `router.js` verwiesen. Zusätzlich wird ejs als Viewengine für die Expressapp festgelegt und der Ordnerpfad deklariert.

####2. router.js
Die 'router.js' im Dienstnutzer hat dieselbe Aufgabe wie der des Dienstgebers. Hier werden den Routen und HTTP-Methoden die verschiedenen Funktionen aus den Controllern zugewiesen.

####3. Controller
Die Controller des Dienstnutzers greifen auf die Routen des Dienstgebers zu. Hierbei wird das Modul ``request-promise`` benutzt. Dies ermöglicht, bei den asynchronen Anfragen entsprechend auf die Antworten zu reagieren. In unserem Fall schicken die Controller das empfangene JSON-Objekt weiter und setzen den Statuscode. 

####Login
Die Verarbeitung der Logindaten findet auf dem Dienstnutzer statt. Dieser fragt beim Dienstgeber mit dem Loginnamen die Daten über den User ab und vergleicht die Passwörter. Stimmen diese überein, wird die Session gesetzt. 