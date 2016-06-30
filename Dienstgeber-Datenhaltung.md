##User

Informationen über User werden als Hash gespeichert. Dabei wird einem Key also `user:1000` mehrere Key-Value paare zugeordnet. Das hat den Vorteil, dass sich einzelne Werte einzeln ändern lassen, z.B. das Passwort oder die Email-Adresse. Die Id wird aus dem Wert des Keys `next_user_id` gelesen, der bei jeder Erstellung eines Users inkrementiert wird.

`HMSET user:1000 name musteruser passwd P1pp0 mail musteruser@mustermail.de`

Außerdem wird in einem weiteren Hash der Username als Key und die Id des Users als Wert gespeichert.

`HSET users musteruser 1000 `

Das eröffnet die Möglichkeit, die Existenz eines Benutzernamens zu überprüfen, sowie die Informationen des Benutzers über nem Namen abzurufen. Dies ist besonders bei der Überprüfung der Logindaten wichtig.

##Artikel

Ein Artikel wird als einfaches Key-Value-Paar gespeichert, wo bei die Id analog zu User aus einem Zähler Key stammt: `next_article_id`.

`SET article:1000 {"name":"neuer buggati","description":"Es ist der neue Bugatti","price":"15","storage":"15","id":"1000"}`

Die Id in dem JSON Dokument wird nicht beim Post übergeben und Stamt auch aus dem Zähler um Konflikten vorzubeugen. Sie wird aber trotzdem schon mit gespeichert, da sie bei der Späteren Verarbeitung benötigt wird.

Alle IDs der Artikel werdenaußer dem zur Liste `articles` hinzugefügt. Zwar könnte man auch alle Datensätze nach Keys durchsuchen, die dem Muster `article*` entsprechen, aber gerade im Bezug auf die Implementierung der Produktkategorien, macht ein solches Vorgehen Sinn. Diese sind nämlich ebenfalls als liste realisiert, d.h. beim Anlegen eines Artikels wird dessen id sowohl inder Liste `articles` als auch in der Liste maximal einer Kategorie gespeichert.

##Warenkorb
Auch der Warenkorb ist als Hash angelegt. Seine id entspricht der das Users, zu dem er gehört. Die Artikel werden gespeichert, indem die Id des Artikels als Key fungiert, und die Stückzahl als Wert:

`HMSET cart:1000 0 14 44 35`

Wenn man den Warenkorb ausgeben will, wird dei Id des Artikels durch die Informationen ersetzt und die Information über Anzahl hinzugefügt.

Der Warenkorb wird nach einer Stunde ohne hinzufügen eines Artikels oder Kaufens automatisch gelöscht. Da er theoretisch Artikel enthalten könnte, die garnicht mehr existieren. Diese werden zwar nicht mit ausgegeben, sind aber weiterhin im Hash enthalten, da es zu umständlich wäre alle gelöschten Artikel aus allen Warenkörben zu löschen. Um diesen eigentlich falschen Zustand nicht persistent zu halten, hat der Warekorb eine Expiretime.


##Kategorien
Kategorien können nur zu Darstellungs zwecken gelesen werden. Die Erstellung oder das Löschen geschieht in Abhängigkit von den Artikeln.

Um eine Übersicht aller Kategorien gewährleisten zu können sind die Namen derer in einem Set gespeichert. So kann die Kategorie bei jedem erstellen eines Produktes erneut in das Set geschrieben werden, ohne Duplikate zu riskieren, da eine Reihenfolge nicht wichtig ist, spart man sich so die vorherige Existenz zu überprüfen.

`SADD categorys lebensmittel`