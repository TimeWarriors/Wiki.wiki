## IFTTT REST Api uml diagram.
![Image of the IFTTT rest api uml diagram](http://i.imgur.com/2ii4MP9.png)

* 0.A : Servern initieras och den i tur initerar queueHandler och scheduleHanlder.
* 0.B : När queueHandler initieras så skapas också en timer som körs klockan 5 på morgonen varje dag. Denna timern hämtar schemat för alla användare för dagen med hjälp av deras namn i usersettings.json och initerar events för varje tid på dagen en ändring av publik data ska ske.
* 0.C : När ändring sker av publik data så skrivs det in i usersettings.json och sen skickas det till klienten via en socket emit så klienten kan uppdateras direkt.

* 1.A : En användares IFTTT recept anropar servern med data.
* 1.B : Det givna ID:et verifieras med hjälp av data från usersettings.json och om det är redigt så går användaren vidare till steg 2. Annars händer inget.

* 2.A : Användaren läggs till i en kö.
* 2.B : Om en kö inte redan är aktiv så skapas en ny på 30 sekunder. Alla andra användare som ändrar sin status inom 30 sekunder går med i denna kö.
* 2.C : När en kö timer är klar så ändras den publika datan på alla som är i kön och skrivs över i usersettings.json.
* 2.D : En socket emit med den publika datan skickas till klienten.

* 3.A : När klienten körs så hämtas alla publik data ifrån servern.
* 3.B : Varje gång en uppdatering har skett så har denna datan skickats till socket från servern som uppdaterar klienten med visualiseringen av den nya datan.

## Main system uml diagram.
![Image of the main system uml diagram](http://i.imgur.com/9FKkm2t.png)

## SlackReader UML diagram (This is too be implemented in the Main System diagram)
![Slackreader UML diagram](http://i.imgur.com/iYPVKwc.png)