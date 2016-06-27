| Ressource        |Methode| Semantik                                                     | content-type (req)  | content-type(res)|
|------------------|-------|--------------------------------------------------------------|---------------------|------------------|
| /article         | GET   | Alle Artikel anzeigen                                         | text/plain         | application/JSON |
| /article/{id}    | GET   | Artikel anhand ID anzeigen                                    | text/plain         | application/JSON |
| /article         | POST  | Neue Artikel einstellen                                       | application/JSON   | text/plain       |
| /article         | DELETE| Bestimmten Artikel löschen                                    | text/plain         | text/plain       |
| /article         | PUT   | Artikel updaten                                               | application/JSON   | text/plain       |
| /user            | GET   | Alle User anzeigen                                            | text/plain         | application/JSON |
| /user/{id}       | GET   | Einzelner User mit genaueren Informationen anzeigen           | text/plain         | application/JSON |
| /user            | POST  | Neue User einstellen                                          | application/JSON   | text/plain       |
| /user/{id}       | DELETE| Bestimmten User löschen                                       | text/plain         | text/plain       |
| /cart/{id}       | GET   | Gib den Warenkorb eines Benutzers aus                         | text/plain         | application/JSON |
| /cart/{id}       | POST  | Artikel dem Warenkorb hinzufügen                              | application/JSON   | application/JSON |
| /cart/{id}       | Patch | Artikel aus dem Warenkorb entfernen                           | text/plain         | text/plain       |
| /cart/{id}       | DELETE| Warenkorb entfernen                                           | text/plain         | text/plain       |
