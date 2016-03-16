## <u>**API:er**</u>

För att kunna genomföra & ta del utav vårt arbete så måste man använda sig utav följande API:er:

### <strike>LiveCoding</strike>

### Slack

Vi använder oss utav Slacks API för att kunna läsa av & hämta ut meddelande ifrån en ett specifikt chatrum som representerar en kurs. Varje gång det pågår en föreläsning så har elever en möjlighet att skriva en fråga eller ett varningsmeddelande till läraren i det specifika chatrummet för kursen. Med hjälp utav vår modul som vi har byggt så visas meddelandet som eleven har skrivit på en skärm som läraren kan läsa av utan att behöva stå vid en dator.


### Philips HUE

Huvuduppgiften med vårt arbete är att visualisera med hjälp utav lampor en status på en specifik sal. Om den är ledig, om det börjar närma sig en bokning på schemat för salen eller om salen är upptagen. Varje sal har en egen lampa med ett eget ID som representerar just den specifika salen som den sitter inkopplad i.
 
Lamporna som är inkopplade är av typen Philips HUE, med en teknik som gör det möjligt att ändra färg, brightness eller om den ska lysa konstant eller om den ska blinka. För att ta del & ändra de möjligheterna så måste man använda sig utav Philips HUE:s API. I vår modul som vi har byggt kring lamporna har vi använt oss utav Philips HUE:s API för att hämta ut en specifik lampa & ändra de möjligheter som tidigare har nämnst med hjälp av att ange ett unikt ID som representerar en specifik sal.


### IFTTT
Vi använder oss utav IFTTT:s API för en närvaroklient i vårt projekt. Lärarna som har IFTTT installerat på sina mobiler ändrar i sina inställningar inom vilken radie de tycker att de ska visas som tillängliga i skolan/på jobb. Vi behandlar API:et i den skala att vi ber om en request ifrån varje lärare. När deras inställningar slår om att de är inom sin inställda radie så skickas en PUT ifrån deras mobiler till vår server som i sin tur uppdaterar klienten bereonde på vilken data som har skickats.


### Socket.io
Socket.io är ett ramverk för att uppdatera DOM:en på en hemsida eller applikation utav att användaren ska behöva uppdatera sidan manuellt. Ett bra exempel är en chatapplikation. Men i vårt fall så passar Socket.io perfekt ihop med vår modul som vi har byggt för vår närvaroklient. Så när en PUT skickas ifrån IFTTT så uppdaterars närvaroklientens DOM automatiskt med hjälp utav Socker.io

## <u>Driftsättning</u>
* node.js server som körs lokalt på skolan

**Versionshantering**
* git och github

**Dokumentation**
* Github wiki

**Kodspråk**
* JavaScript

**Testning**
* Manuellt
* Mocha

**Driftsättning timelamp**

Ladda ner repositoriet TimeLamp. Kör npm install och starta sedan app.js med node som ligger i roten.

**Driftsättning IFTTT_RestApi**

Ladda ner repositoriet IFTTT_RestApi. Kör npm install och starta server.js som ligger i roten med node.

**Användning av TimeEdit API**

I ett node projekt:
Skriv npm install timeeditapi så kommer modulen att laddas ner som du sedan kan använda i ditt egna projekt. 