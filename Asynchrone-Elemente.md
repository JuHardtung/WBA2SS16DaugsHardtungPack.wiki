
##Asynchronität

Asynchronität vom Dienstgeber wurde mit Faye realisiert. Der Faye Endpunkt ist http://localhost:10000/faye. Publisher und Subscriber verbinden sich mit diesem.

##Publisher

Wenn der Admin eine Nachricht veröffentlicht, wird diese zunächst an den Faye-Server geschickt.

##Subscriber

Jeder Client erzeugt einen Faye-Client, der sein Socket so konfiguriert, dass er auf den Channel "news" reagiert. 
Sendet der Server nun eine Nachricht auf diesem Channel, wird ein Alert getriggert, der die Nachricht bei jedem Client  anzeigt.


##AJAX
Viele Requests vom Client zu Dienstnutzer sind asynchron mittels AJAX realisiert. Das hat den Vorteil, dass dynamisch ohne Pagereload auf den Response reagieren werden kann. So kann z.B. bei der Anmeldung bei falschen Daten ein Alert angezeigt werden, ohne direkt eine Fehlerseite laden zu müssen. So kann der Nutzer direkt den nächsten Anmeldeversuch starten.

##Mögliche Verwendung

Im Bezug auf unseren Anwendungsfall ist eine solche Funktion nützlich, um Nutzer welche sich gerade auf der Seite befinden, über neue Angebote oder Preisänderungen zu informieren. Weitere Informationen darüber befinden sich in der Kategorie [Nicht umgesetzt](https://github.com/JuHardtung/WBA2SS16DaugsHardtungPack/wiki/Anwendungslogik)