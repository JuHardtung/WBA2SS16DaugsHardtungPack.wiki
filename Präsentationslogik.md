Für das Projekt wurde die Template-Engine EJS verwendet, welche im Workshop vorgestellt wurde. Um Views zu rendern wurde das ``EJS-Modul`` für express benutzt. Dieses erlaubt das Laden eines View-File ohne das ``File System`` Modul für express zu benötigen.
Mit dem EJS-Modul genügt es die ``res.render``-Funktion aufzurufen.

``res.render('pfad', 'objekt_in_der_view');``

Um doppelten Code zu vermeiden wurden Header und Footer extern umgesetzt und für jeden View  per ``<%- include ** %>`` mit eingebunden. Somit erhält jede Seite eine Navigationsbar und benötigte JavaScript Dateien. 

Die View-Pages sind in Ordnern mit dem Namen ihrere jeweiligen Ressource unterteilt und wurden soweit möglich nach den Controller-Funktionen benannt.

Um möglichst wenig Zeit in die visuelle Gestaltung zu investieren, wurde das CSS-Framework [Bootstrap](http://getbootstrap.com/) verwendet. Dieses bietet eine Vielzahl von Komponenten, welche das Erstellen des Shopdesigns vereinfachten.