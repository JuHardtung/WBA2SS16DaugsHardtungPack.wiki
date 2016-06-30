## Artikel aktualisieren

Artikel können zwar angelegt, deren Daten aber nicht aktualisiert werden. Wenn Artikel ausverkauft sind, müssten diese gelöscht und neu eingestellt werden, da der Lagerbestand nicht geändert werden kann.

## Suchfunktion

Eine weitere Idee war die Implementierung einer Suchfunktion. Diese sollte dem Benutzer bei der Orientierung auf der Website helfen. Aufgrund von Zeitmangel konnte dieses Feature bis zum ersten Abgabetermin noch nicht umgesetzt werden.

## Warenkorb Notifikation Badges

Fügt der Nutzer einen Artikel in den Warenkorb hinzu, wird ein BootstrapDialog angezeigt. Eleganter könnte man dies mit einer Notifikations-Badge, in der die Anzahl der im Warenkorb befindlichen Artikel angezeigt werden. Dies würde jedoch weitere Datenbankanfragen benötigen.

## Bezahlvorgang

Aufgrund der Komplexität eines Bezahlvorgangs wurde auf die Implementierung verzichtet. Beim Checkout wird jetzt nur die gekaufte Menge von der Lagermenge abgezogen.

## Sicherheit

Das ganze Loginsystem ist eher zweckmäßig als sicher. Passwörter werden nicht verschlüsselt und auf dem Dienstgeber gibt es keinerlei Authentifizierungsmechanismen. Jeder Der die IP-Adresse kennt, kann alle Daten abrufen. Das ist eigentlich nicht korrekt, schien uns aber im Angesicht des Projektrahmens als aureichend.
