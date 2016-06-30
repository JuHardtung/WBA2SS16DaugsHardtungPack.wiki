Grundsätzlich wurde zunächst definiert, welche Ressourcen für einen Webshop benötigt werden. Dann galt es zu Überlegen , welche der CRUD-Methoden (Create, Read, Update and Delete) benötigt werden. 
Als Grundressourcen wurde identifiziert: 
* Article
* User
* Cart
* Category

Die Methoden wurden dann den entsprechenden HTTP-Verben zugeordnet (Create = POST, Read = GET, Update = PUT, Delete = DELETE).

Nicht für jede Ressource wurden alle Methoden realisiert. Teilweise haben wir auch dem 'PATCH' dem Verb 'PUT' vorgezogen, wenn nur Teile einer Ressource geupdatet werden mussten, z.B. das Passwort eines Users ändern.

Des Weiteren wurden verschiedene Query-Funktionalitäten implementiert. So kann man die Artikel und User nach ID und User sogar nach Namen filtern.

