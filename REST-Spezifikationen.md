Ressource           | Methode | Semantik                              | content-type (req) | content-type(res)
------------------- | ------- | ------------------------------------- | ------------------ | -----------------
**Artikel**         |         |                                       |                    |
/article            | GET     | Alle Artikel anzeigen                 | text/plain         | application/JSON
/article            | POST    | Neue Artikel einstellen               | application/JSON   | application/JSON
/article/{id}       | GET     | Artikel anhand ID anzeigen            | text/plain         | application/JSON
/article/{id}       | DELETE  | Bestimmten Artikel löschen            | text/plain         | text/plain
**User**            |         |                                       |                    |
/user               | POST    | Überprüfung der Logindaten            | application/JSON   | application/JSON
/user/new           | POST    | Neue User erstellen                   | application/JSON   | application/JSON
/user/password      | PATCH   | Password des Users ändern             | application/JSON   | application/JSON
/user/mail          | PATCH   | Email des Users ändern                | application/JSON   | application/JSON
**Warenkorb**       |         |                                       |                    |
/cart/{id}          | GET     | Gib den Warenkorb eines Benutzers aus | text/plain         | application/JSON
/cart/{id}          | POST    | Artikel dem Warenkorb hinzufügen      | application/JSON   | application/JSON
/cart/{id}          | Patch   | Artikel aus dem Warenkorb entfernen   | application/JSON   | application/JSON
/cart/{id}          | DELETE  | Warenkorb entfernen                   | text/plain         | application/JSON
/cart/{id}/checkout | GET     | Waren im Warenkorb kaufen             | text/plain         | application/JSON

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
   "storage":1},
{"id":1,     
   "name":"VW",
   "description":"Das Auto",
   "price":1,
   "storage":1000},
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
"storage":169
}   
Returns: 200 OK
```

# Ressource: /article/{id}

## Bestimmten Artikel löschen

```
DELETE /article/{id} HTTP/1.1   
Param: int id
Returns: 200 OK
```

## Bestimmten Artikel anzeigen

```
GET /article/{id} HTTP/1.1   
Param: int id
Returns: 200 OK
{
   "id":1,     
   "name":"Bugatti",
   "description":"Es ist der 'neue Bugatti'",
   "price":999999,
   "storage":1
}
```

# Ressource: /user

## Bestimmten Artikel löschen

```
DELETE /user/{id} HTTP/1.1   
Param: int id
Returns: 200 OK
```

## Bestimmten User anzeigen

```
GET /user/{id} HTTP/1.1   
Param: int id
Returns: 200 OK
{
   "id":1,     
   "name":"Karl",
   "passwd":"sicheresPWD",
   "mail": "karl@test.de"
}
```


# Ressource: /cart/{id}

## Artikel zum Warenkorb hinzufügen

```
POST /cart/0 HTTP/1.1   
Example Post:   
{"id":2,   
"qty":5
}   
Returns: 200 OK
```


## Warenkorb ausgeben

```
GET /cart/0 HTTP/1.1    
Param: -
Returns: 200 OK
[
{"id":1,     
   "name":"VW",
   "description":"Das Auto",
   "price":1,
   "storage":1000},
...]
```

## Artikel aus dem Warenkorb löschen

```
PATCH /cart/0 HTTP/1.1    
Param: int itemid  
Returns: 200 OK

```

## Warenkorb löschen

```
DELETE /cart/0 HTTP/1.1    
Param: -
Returns: 200 OK

```

# Ressource: /cart/{id}/checkout

## Warenkorb kaufen

```
GET /cart/0 HTTP/1.1    
Param: -
Returns: 200 OK

```
