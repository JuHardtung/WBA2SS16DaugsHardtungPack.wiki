Die Projektidee, einen Onlineshop zu erstellen, fanden wir in der Gruppe schnell.

Angefangen wurde mit dem Dienstgeber, den wir zunächst ohne Struktur in einer `app.js` schrieben. Nachdem jedoch einige Funktionen fertig waren, wurde es unübersichtlich und wir suchten nach einer für uns passenden Struktur. Wir entschieden uns die Routen, die Controller und den Server bzw. den Client in einzelne Dateien zu unterteilen.

Nachdem die vorhandenen Funktionen auf die neue Struktur umgestellt wurden, stellten wir den Dienstgeber mit den in den Usecases formulierten Funktionen fertig. Anschließend wurde der Dienstgeber mit den zugehörigen Routen und Views implementiert. Für die Views nutzten wir einfachheitshalber das Bootstrapframework und kombinierten es mit passendem EJS.

Zum Schluss wurden die bestehenden Funktionen ausgebaut und verbessert. Unter anderem wurden die Dienstgeberresponses komplett auf Application/Json umgestellt und die Routen neu definiert, um keine Verben zu enthalten.

##Probleme

* Die NoSQL Datenbankstruktur war uns bisher noch nicht bekannt, weshalb wir unsicher waren, welche Strukturen für welche Daten am sinnvollsten sind (z.B. User als Hashmap oder als Liste).
* Geplant war, die Artikel über `/article/id` erreichbar zu machen. Jedoch wurden auf diesem Pfad die "public files" wie CSS nicht geladen.