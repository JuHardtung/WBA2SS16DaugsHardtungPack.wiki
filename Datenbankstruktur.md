#Datenbankstruktur

##Artikel
####Einzelner Artikel

Jeder Artikel wird in einem eigenen KEY gespeichert. Ein ArtikelKey besteht aus `article:*id*` und enthält _id_, _namen_, _beschreibung_, _preis_ und _lageranzahl_ in JSON-Format.


```javascript
SET article:*id* {"id": *, "name": "*", "beschreibung": "*", "preis": *, "lageranzahl": *}
```
####Artikelliste

Dazu gibt es eine Liste `articles`. In dieser werden alle ArtikelIDs gespeichert.


```javascript
RPUSH articles id
```


##User
####Einzelne User

Wie auch bei den Artikeln wird  jeder User in einem eigenen KEY gespeichert. Ein UserKey besteht aus `user:id` und enthält _id_, _vorname_, _nachname_, _email_ und _passwort_ im JSON-Format.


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
