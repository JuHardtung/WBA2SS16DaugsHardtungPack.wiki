##User

Informationen über User werden als Hash gespeichert. Dabei wird einem Key, also `user:1000`, mehrere Key-Value Paare zugeordnet. Das hat den Vorteil, dass sich Werte einzeln ändern lassen, z.B. das Passwort oder die E-Mail-Adresse. Die Id wird aus dem Wert des Keys `next_user_id` gelesen, welcher bei jeder Erstellung eines Users inkrementiert wird.

`HMSET user:1000 name musteruser passwd P1pp0 mail musteruser@mustermail.de`

Außerdem wird in einem weiteren Hash der Username als Key und die Id des Users als Wert gespeichert.

`HSET users musteruser 1000 `

So besteht die Möglichkeit, die Existenz eines Benutzernamens zu überprüfen, sowie die Informationen des Benutzers über  den Namen abzurufen. Dies ist besonders bei der Überprüfung der Logindaten wichtig.

##Artikel

Ein Artikel wird als einfaches Key-Value-Paar gespeichert, wobei die Id analog zum User aus einem Zähler Key stammt: `next_article_id`.

`SET article:1000 {"name":"neuer buggati","description":"Es ist der neue Bugatti","price":"15","storage":"15","id":"1000"}`

Die Id in dem JSON Dokument wird nicht beim Post übergeben und stammt auch aus dem Zähler, um Konflikten vorzubeugen. Sie wird aber trotzdem schon mit gespeichert, da sie bei der späteren Verarbeitung benötigt wird.

Alle IDs der Artikel werden außerdem zur Liste `articles` hinzugefügt. Zwar wäre es auch möglich, alle Datensätze nach Keys zu durchsuchen, die dem Muster `article*` entsprechen, aber gerade im Bezug auf die Implementierung der Produktkategorien macht die von uns implementierte Struktur Sinn. Die Produktkategorien sind ebenfalls als Liste realisiert, d.h. beim Anlegen eines Artikels wird dessen Id sowohl in der Liste `articles`, als auch in der Liste maximal einer Kategorie gespeichert.

##Warenkorb
Auch der Warenkorb ist als Hash angelegt. Seine Id entspricht der des Users, zu dem er gehört. Die Artikel werden gespeichert, indem die Id des Artikels als Key fungiert, und die Stückzahl als Wert:

`HMSET cart:1000 0 14 44 35`

Wenn der Warenkorb ausgegeben werden soll, wird die Id des Artikels durch die Artikelinformationen ersetzt und die Information über Anzahl hinzugefügt.

Der Warenkorb wird nach einer Stunde ohne Hinzufügen eines Artikels oder Kaufens automatisch gelöscht, da er theoretisch Artikel enthalten könnte, die gar nicht mehr existieren. Diese werden zwar nicht mit ausgegeben, sind aber weiterhin im Hash enthalten, da es uns aus Zeitgründen noch nicht möglich war, gelöschte Artikel aus allen Warenkörben zu löschen. Um diesen eigentlich falschen Zustand nicht persistent zu halten, hat der Warenkorb eine Expiretime.


##Kategorien
Kategorien können nur zu Darstellungszwecken gelesen werden. Die Erstellung oder das Löschen geschieht in Abhängigkit von den Artikeln.

Um eine Übersicht aller Kategorien gewährleisten zu können, sind die Namen derer in einem Set gespeichert. So kann die Kategorie bei jedem Erstellen eines Produktes erneut in das Set geschrieben werden, ohne Duplikate zu riskieren. Da eine Reihenfolge hier nicht wichtig ist, spart man sich so die vorherige Existenz zu überprüfen.

`SADD categorys lebensmittel`