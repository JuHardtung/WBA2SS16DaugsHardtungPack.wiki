Grundsätzlich wurde zunächst definiert, welche Ressourcen für einen Webshop benötigt werden. Dann galt es zu Überlegen , welche der CRUD-Methoden (Create, Read, Update and Delete) benötigt werden. 
Als Grundressourcen wurde identifiziert: 
* Article
* User
* Cart
* Category

Die Methoden wurden dann den entsprechenden HTTP-Verben zugeordnet (Create = POST, Read = GET, Update = PUT, Delete = DELETE).

Nicht für jede Ressource wurden alle Methoden realisiert. Teilweise wurde 'PATCH' dem Verb 'PUT' vorgezogen, wenn nur Teile einer Ressource geupdatet werden mussten. Ein Beispiel dafür ist das Ändern des Passworts eines Users.

Des Weiteren wurden verschiedene Query-Funktionalitäten implementiert. So ist es möglich, die Artikel und User nach ID und User zusätzlich nach Namen zu filtern.

