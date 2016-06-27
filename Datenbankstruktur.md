#Datenbankstruktur

##Artikel
####Einzelner Artikel

Jeder Artikel wird in einem eigenen KEY gespeichert. Ein ArtikelKey besteht aus `article:*id*` und enthält _id_, _name_, _descr_, _price_ und _storage_ in JSON-Format.


```javascript
SET article:*id* {"id": *, "name": "*", "descr": "*", price": *, "storage": *}
```
####Artikelliste

Dazu gibt es eine Liste `articles`. In dieser werden alle ArtikelIDs und ihre passenden Artikelnamen gespeichert.
So kann eine einfache Zuordnung zwischen ID und ArtikelNamen erreicht werden.


```javascript
RPUSH articles id
```

####Nächte Artikel Id

Zudem wird in einem KEY eine `next_article_id` gespeichert, welche angibt, mit welcher ID der nächste Artikel zugeordnet wird. Diese ID inkrementiert nach dem Erstellen eines neuen Artikels.

##User
####Einzelne User

Wie auch bei den Artikeln wird  jeder User in einem eigenen KEY gespeichert. Ein UserKey besteht aus `user:id` und enthält _id_, _name_, _mail_ und _passwort_ im JSON-Format.


```javascript
HMSET user:id name * passwd * mail *
```

Beispiel eines validen Users:

```javascript
{
"name": "Karl",
"passwd": "sicheresPWD",
"mail": "karl@test.de"
}
```

####Userliste

```javascript
RPUSH users user:id
```

## Warenkorb

Jeder Warenkorb wird abhängig von der User ID gespeichert. Ein CartKey besteht aus `cart:id` und enthält _articleID_ und _quantity_.


```javascript
SET cart:id [{ "id": *, "quantity": *}, {"id": *, "quantity": *}]
```




##Noch nicht fertig

> ###Authentifizierung

> `HSET auths token 1000`

> Enthält alle Sessions mit den jeweiligen Usern. "token" ist dabei die SessionID

> `HSET user:1000 auth token`

> Schreibt die SessionID zusätzlich zum User.

> ###UserID vergabe
> `GET next_user_id`

> Gibt die nächste freie UserID an. Wird bei Erstellung eines neuen Users inkrementiert.
