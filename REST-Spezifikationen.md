| Ressource        |Methode| Semantik                                                     | content-type (req)  | content-type(res)|
|------------------|-------|--------------------------------------------------------------|---------------------|------------------|
| /article         | GET   | Alle Artikel anzeigen                                         | text/plain         | application/JSON |
| /article         | POST  | Neue Artikel einstellen                                       | application/JSON   | text/plain       |
| /article/{id}    | GET   | Artikel anhand ID anzeigen                                    | text/plain         | application/JSON |
| /article/{id}         | DELETE| Bestimmten Artikel löschen                                    | text/plain         | text/plain       |
| /user            | GET   | Alle User anzeigen                                            | text/plain         | application/JSON |
| /user/{id}       | GET   | Einzelner User mit genaueren Informationen anzeigen           | text/plain         | application/JSON |
| /user            | POST  | Neue User einstellen                                          | application/JSON   | text/plain       |
| /user/{id}       | DELETE| Bestimmten User löschen                                       | text/plain         | text/plain       |
| /cart/{id}       | GET   | Gib den Warenkorb eines Benutzers aus                         | text/plain         | application/JSON |
| /cart/{id}       | POST  | Artikel dem Warenkorb hinzufügen                              | application/JSON   | application/JSON |
| /cart/{id}       | Patch | Artikel aus dem Warenkorb entfernen                           | text/plain         | text/plain       |
| /cart/{id}       | DELETE| Warenkorb entfernen                                           | text/plain         | text/plain       |

## Ressource: /article
### Alle Artikel anzeigen
```
GET /article/ HTTP/1.1    
Param: - 
Returns:  
[ 
{
   "id":1,     
   "name":"Bugatti",
   "description":"Es ist der 'neue Bugatti'",
   "price":999999, 
   "storage":1}, 
...]
```  

### Artikel hinzufügen
```
POST /article/ HTTP/1.1   
Example Post:   
{"id":2,   
"name":"Ball",   
"description":"Er ist rund und toll.!",   
"price":1,   
"storage":169}   
Returns: 200 OK
```
## Ressource: /article/{id}
### Bestimmten Artikel löschen
```
DELETE /article/{id} HTTP/1.1   
Param: int id
Returns: 200 OK
```
### Bestimmten Artikel anzeigen
```
GET /article/{id} HTTP/1.1   
Param: int id
Returns: 200 OK
{
   "id":1,     
   "name":"Bugatti",
   "description":"Es ist der 'neue Bugatti'",
   "price":999999, 
   "storage":1}
```