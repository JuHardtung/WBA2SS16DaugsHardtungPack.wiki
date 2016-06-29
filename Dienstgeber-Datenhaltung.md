##User

Informationen über User werden als Hash gespeichert. Dabei wird einem Key also `user:1000` mehrere Key-Value paare zugeordnet. Das hat den Vorteil, dass sich einzelne Werte einzeln ändern lassen, z.B. das Passwort oder die Email-Adresse. Die Id wird aus dem Wert des Keys `next_user_id` gelesen, der bei jeder Erstellung eines Users inkrementiert wird.

`HMSET user:1000 name musteruser passwd P1pp0 mail musteruser@mustermail.de`

Außerdem wird in einem weiteren Hash der Username als Key und die Id des Users als Wert gespeichert.

`HSET users musteruser 1000 `

Das eröffnet die Möglichkeit, die Existenz eines Benutzernamens zu überprüfen, sowie die Informationen des Benutzers über nem Namen abzurufen. Dies ist besonders bei der Überprüfung der Logindaten wichtig.