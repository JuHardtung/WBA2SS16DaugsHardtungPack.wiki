### 1: Anlegen eines neuen Accounts

**Akteur:** Benutzer  
**Auslöser:** Besucht die Website und möchte Artikel kaufen.  
**Vorbedingung:** Keine  
**Ablauf:**
*  Benutzer klickt auf "Anmelden" -> "Registrieren"
*  Benutzer gibt einen "Benutzernamen", seine "E-Mail-Adresse" und ein "Passwort" an
*  Benutzer klickt auf "Registrieren"

**Nachbedingung:** Ein neuer Benutzeraccount wurde angelegt  
**Ende:** Benutzer kann sich nun mit dem angelegten Account einloggen  


***

### 2: Artikel aussuchen und zum Warenkorb hinzufügen

**Akteur:** Benutzer  
**Auslöser:** Besucht die Website und möchte Artikel kaufen  
**Vorbedingung:**
* Benutzer besitzt einen Account und ist eingeloggt
* n > 0 Artikel verfügbar

**Ablauf:**
*  Benutzer ist auf der Artikelseite  
*  Benutzer klickt auf "In den Warenkorb" für den gewünschten Artikel
* ODER Benutzer klickt auf jeweiligen Artikelnamen um zur Detailseite zu gelangen
    * klickt auf "In den Warenkorb"
* Benutzer klickt auf "Warenkorb"  

**Nachbedingung:** Im Warenkorb des Benutzers befindet sich ein bzw. mehrere Artikel, welche er im Warenkorb aufgelistet sieht  
**Ende:** Benutzer kehrt mit "Weiter einkaufen" zur Artikelseite zurück oder kauft den Artikel mit "Bezahlen"  


***

### 3: Artikel aus Warenkorb löschen + Anzahl ändern

**Akteur:** Benutzer  
**Auslöser:**  Benutzer ist mit seiner Auswahl im Warenkorb unzufrieden  
**Vorbedingung:** Im Warenkorb befinden sich Artikel  
**Ablauf:**
*  Benutzer befinden sich im Warenkorb
*  Benutzer gibt im Textfeld unter "Anzahl" die gewünschte Anzahl an
    * Benutzer klickt auf das blaue Aktualisierungssymbol um die Änderung zu bestätigen
*  ODER Benutzer klickt auf das rote Papierkorbsymbol um den Artikel aus dem Warenkorb zu entfernen

**Nachbedingung:** Im Warenkorb befinden sich die aktualisierten Artikel   
**Ende:** Benutzer kehrt mit "Weiter einkaufen" zur Artikelseite zurück oder kauft den Artikel mit "Bezahlen" 

***

### 4: Artikel zum Shop hinzufügen

**Akteur:** Benutzer  
**Auslöser:**  Benutzer möchte einen Artikel verkaufen  
**Vorbedingung:** Benutzer ist mit dem Administratoraccount eingeloggt  
**Ablauf:**
*  Benutzer ruft die Artikle einstellen Seite auf
*  Benutzer gibt alle Daten des Artikels an
    * Benutzer klickt auf "speichern"
*  ODER Benutzer klickt auf "abbrechen"

**Nachbedingung:** Der eingestelle Artikel ist sowohl in der Artikelübersicht, als auch unter seiner Kategorie zu finden.   
**Ende:** Benutzer wird automatisch auf die Startseite geleitet


***


### 5: Artikel aus dem Shop löschen

**Akteur:** Benutzer  
**Auslöser:**  Benutzer möchte einen Artikel nicht mehr zu Verkauf anbieten
**Vorbedingung:** Benutzer ist mit dem Administratoraccount eingeloggt  
**Ablauf:**
*  Benutzer ruft die Startseite auf
*  Benutzer sieht den Artikel den er löschen möchte
    * Benutzer klickt auf "Artikel löschen"

**Nachbedingung:** Der eingestelle Artikel ist sowohl in der Artikelübersicht, als auch unter seiner Kategorie nicht mehr zu finden.   
**Ende:** Benutzer bleibt auf dieser Seite

### 5: Benutzer löschen

**Akteur:** Benutzer  
**Auslöser:**  Benutzer möchte einen Benutzeraccount löschen
**Vorbedingung:** Benutzer ist mit dem Administratoraccount eingeloggt  
**Ablauf:**
*  Benutzer ruft die Benutzerverwaltung auf
*  Benutzer sieht den Benutzer den er löschen möchte
    * Benutzer klickt auf das Papierkorbsymbol

**Nachbedingung:** Der Benutzer ist in der Benutzer Übersicht nicht mehr aufgelistet und kann sich auch nicht mehr einloggen, da der Account nicht mehr existiert.  
**Ende:** Benutzer bleibt auf dieser Seite

 


 

