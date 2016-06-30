Ressource           | Methode | Semantik                                   | content-type (req) | content-type(res)
------------------- | ------- | ------------------------------------------ | ------------------ | -----------------
**Artikel**         |         |                                            |                    |
/article            | GET     | Alle Artikel anzeigen (Query: category)    | text/plain         | application/JSON
/article            | POST    | Neue Artikel einstellen                    | application/JSON   | application/JSON
/article/{id}        | GET     | Bestimmten Artikel anzeigen                | text/plain         | application/JSON
/article/{id}        | DELETE  | Bestimmten Artikel löschen                 | text/plain         | application/JSON
**User**            |         |                                            |                    |
/user               | GET     | Alle User ausgeben   (Query: name)         | text/plain         | application/JSON
/user/{id}           | GET     | User mit id ausgeben                       | text/plain         | application/JSON
/user               | POST    | Neue User erstellen                        | application/JSON   | application/JSON
/user/{id}           | DELETE  | User löschen (Query: id)                   | application/JSON   | application/JSON
/user/{id}/password  | PATCH   | Password des Users ändern                  | application/JSON   | application/JSON
/user/{id}/mail      | PATCH   | Email des Users ändern                     | application/JSON   | application/JSON
**Warenkorb**       |         |                                            |                    |
/cart/{id}          | GET     | Gib den Warenkorb eines Benutzers aus      | text/plain         | application/JSON
/cart/{id}          | POST    | Artikel dem Warenkorb hinzufügen           | application/JSON   | application/JSON
/cart/{id}          | Patch   | Artikel aus dem Warenkorb entfernen        | application/JSON   | application/JSON
/cart/{id}          | DELETE  | Warenkorb entfernen                        | text/plain         | application/JSON
/cart/{id}/checkout | GET     | Waren im Warenkorb kaufen                  | text/plain         | application/JSON
**Kategorie**       |         |                                            |                    |
/category           | GET     | Gib alle Kategorien aus                    | text/plain         | application/JSON

# Ressource: /article

## Alle Artikel anzeigen

```
GET /article/ HTTP/1.1    
Param: -
Returns:  
[
{"id":0,     
   "name":"Bugatti",
   "description":"Es ist der 'neue Bugatti'",
   "price":999999,
   "storage":1,
   "category":"Auto"
},
{"id":1,     
   "name":"VW",
   "description":"Das Auto",
   "price":1,
   "storage":1000},
   "category": "Auto",
...]
```

## Artikel hinzufügen

```
POST /article/ HTTP/1.1   
Example Post:   
{"id":2,   
"name":"Ball",   
"description":"Er ist rund und toll.!",   
"price":1,   
"storage":169,
"category": "Spielzeug"
}   
Returns: 200 OK
```

# Ressource: /article/{id}

## Bestimmten Artikel löschen

```
DELETE /article/:id HTTP/1.1   
Param: int id
Returns: 200 OK
{"msg":"Artikel gelöscht."}
```

## Bestimmten Artikel anzeigen

```
GET /article/:id HTTP/1.1   
Param: int id
Returns: 200 OK
{
   "id":1,     
   "name":"Bugatti",
   "description":"Es ist der 'neue Bugatti'",
   "price":999999,
   "storage":1,
   "category": "Auto"
}
```

# Ressource: /user

## User Login /user
```
POST /user HTTP/1.1   
Example Post:   
{"user":"Klaus",   
"passwd":"sicherespasswort"
}   
Returns: 200 OK
{"id": id,
"msg": "Successfully logged in!"
}
```

## User Anmeldung /user
```
POST /user/new HTTP/1.1   
Example Post:   
{"user":"Klaus",   
"passwd":"sicherespasswort",
"mail":"a@b.de"
}   
Returns: 201 OK
{"code":201, 
"msg":"Benutzer erfoldgreich erstellt!", 
"type":"ok"
}
```

## Passwort Ändern /user/{id}/password
```
POST /user/{id}/password HTTP/1.1   
Example Post:   
{   
"passwd":"sicherespasswort"
}   
Returns: 200 OK
{"code":200, "msg":"Passwort erfolgreich geändert", "type":"ok"}
```

## Email Ändern /user/{id}/mail
```
POST /user/{id}/mail HTTP/1.1   
Example Post:   
{  
"mail":"a@b.de"
}   
Returns: 200 OK
{"code":200, "msg":"Email erfolgreich geändert", "type":"ok"}
```

## User löschen /user/{id}
```
DELETE /user/{id} HTTP/1.1   
Returns: 200 OK
{"code":200, "msg":"User erfolgreich geändert", "type":"ok"}
```

# Ressource: /cart/{id}

## Artikel zum Warenkorb hinzufügen

```
POST /cart/:id HTTP/1.1   
Example Post:   
{"id":2,   
"qty":5
}   
Returns: 200 OK
{"msg":"Item added."}
```


## Warenkorb ausgeben

```
GET /cart/:id HTTP/1.1    
Param: -
Returns: 200 OK
[
{"id":1,     
   "name":"VW",
   "description":"Das Auto",
   "price":1,
   "storage":1000},
   "category": "Auto"
...]
```

## Artikel aus dem Warenkorb löschen

```
PATCH /cart/:id HTTP/1.1    
Param: int itemid  
Returns: 200 OK
{"msg":"Item deleted"}
```

## Warenkorb löschen

```
DELETE /cart/:id HTTP/1.1    
Param: -
Returns: 200 OK
{"msg":"Cart deleted"}
```

# Ressource: /cart/{id}/checkout

## Warenkorb kaufen

```
GET /cart/:id/checkout HTTP/1.1    
Param: -
Returns: 200 OK
{"msg":"Checked Out."}

```


# Ressource: /category

## Kategirien ausgeben

```
GET /category HTTP/1.1    
Param: -
Returns: 200 OK
['lebensmittel','autos']

```
