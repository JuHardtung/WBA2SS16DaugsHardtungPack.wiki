#Datenbankstruktur

##User
####Einzelner User

Jeder User wird in einem Hash gespeichert. Der Aufbau eines Keys für jeden Users besteht aus `user:id` und enthält _name_, _passwd_ und _mail_.


```javascript
HMSET user:id name ** passwd ** mail **
```
####Alle User

Dazu gibt es einen Hash `users`. In diesem werden alle UserIDs und ihre passenden Usernamen gespeichert. Der Keys zu einer UserID ist der jeweilige Name des Users. So kann eine einfache Zuordnung zwischen ID und Usernamen erreicht werden.


```javascript
HSET users name id
```

####Nächste User Id

Vor dem Erstellen eines neuen Users muss überprüft werden, mit welcher ID der anzulegende User gekennzeichnet wird.
Dazu wird in einem KEY eine `next_user_id` gespeichert. Diese inkrementiert nach jedem Erstellen eines neuen Users.

##Artikel
####Einzelner Artikel

Jeder Artikel wird in einem eigenen KEY gespeichert. Die Bezeichnung eines Artikel-KEYs hat den gleichen Aufbau wie schon die User, d.h. `article:id`. Ein Artikel besitzt die Informationen zu seinem _name_, _description_, _price_, _storage und seiner _id_. Gespeichert werden die Daten im JSON-Format.


```javascript
SET article:id {"name": "*", "description": "*", "price" "*", "storage": "*", "id": "*"}
```

Beispiel eines validen Users:

```javascript
{
"name": "Karl",
"passwd": "sicheresPWD",
"mail": "karl@test.de"
}
```

####Alle Artikel

Wie schon bei dem User speichern wir alle Artikel in einem Hash. Auch hier ist der Name des Artikels der KEY zu seiner ID

```javascript
HMSET article:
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
