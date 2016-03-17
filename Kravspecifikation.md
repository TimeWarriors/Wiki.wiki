* Samtliga krav är beroende utav följande risker (ID): 2, 3, 4, 5, 6, 7.
* Samtliga baskrav länkar till visions-dokumentet där baskraven är sammanfattade på sidan 4.


### Hög Prio

Man ska enkelt kunna lägga till och ta bort funktionalitet(moduler) ur systemet.   

**Philips hue**

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|1|---|---|Klart|Beskrivning|---|---|1|
|2|---|---|Klart|Beskrivning|---|---|1|
|<strike>3|---|---|<strike>Ej påbörjat|<strike>Beskrivning|---|---|<strike>1, 3, 6, 7|
|<strike>4|---|---|<strike>Ej påbörjat|<strike>Beskrivning|---|---|<strike>1, 3, 6, 7|
|<strike>5|---|---|<strike>Klart|<strike>Beskrivning|---|---|<strike>1, 3, 6, 7|
|6|---|---|Klart|Beskrivning|---|---|1|

<u>Beroende utav riskerna (ID): [1, 8](https://docs.google.com/document/d/1pk9Hyklit5oOOBuY1Gr7LZIAnfM7jvp9J0Z4yu8RKuk/edit?usp=sharing)</u>

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 – Lyser|[1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Systemet skall kunna få en Philips hue lampa lysa i olika färger, ändra ljusstyrka och göra varnings blink.|Klar|
|2 – Bokningar/Föreläsningar|[1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Systemet skall styra lampan utifrån bokningar och föreläsningar.|Klar|
|<strike>3 - Live stream|<strike>1, 3, 6, 7|<strike>Lampan styrs även utifrån om live streamen skulle brytas|<strike>Ej påbörjat|
|<strike>4 – Närliggande bokningar|<strike>1, 3, 6, 7|<strike>Lampan startas igen på morgonen på en satt tid|<strike>Ej påbörjat|
|<strike>5 – Passivt läge/Avstängning|<strike>1, 3, 6, 7|<strike>Efter ett visst klockslag (som inte ännu är bestämt) så ska lampan byta över till en mjukare färg. Detta ska ske efter klockan 5 och lampan går tillbaka till normalt läge vid 8 på morgonen.|<strike>Klart|
|6 - ID|[1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Systemet skall ha ett ID på varje lampa|Klar|


**TimeEdit**

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|7|TimeEdit Skrapa|---|Klart|Beskrivning|---|---|4|

<u>Beroende utav riskerna (ID): [1](https://docs.google.com/document/d/1pk9Hyklit5oOOBuY1Gr7LZIAnfM7jvp9J0Z4yu8RKuk/edit?usp=sharing)<u/>


**TimeLamp**

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|8|---|---|Klart|Beskrivning|---|---|1|
|9|---|---|Klart|Beskrivning|---|---|1|
|10|---|---|Klart|Beskrivning|---|---|1|
|11|---|---|Klart|Beskrivning|---|---|1|
|12|---|---|Klart|Beskrivning|---|---|1|
|13|---|---|Klart|Beskrivning|---|---|1|
|14|---|---|Klart|Beskrivning|---|---|1|
|15|---|---|Klart|Beskrivning|---|---|1|
|16|---|---|Klart|Beskrivning|---|---|1|
|17|---|---|Klart|Beskrivning|---|---|1|
|18|---|---|Klart|Beskrivning|---|---|1|
|19|---|---|Klart|Beskrivning|---|---|1|
|20|---|---|Klart|Beskrivning|---|---|1|

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1.A – class Settings |[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna läsa vilken typ av lampa det är |Klart |
|1.B – class Settings |[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna få ut ett lampId med hjälp av rumId |Klart|
|1.C – class Settings |[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna få ut ett rumId med hjälp av lampId |Klart|
|2.A – class Node Schedule|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna köra en viss function vid en viss tid | klart |
|2.B – class Node Schedule|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna köra en viss function vid en viss tid repeterat | klart |
|2.C – class Node Schedule|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna "emitta" ett visst värde vid en viss tid | klart |
|2.D – class Node Schedule|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna "emitta" ett visst värde vid en viss tid repeterat | klart |
|3 – class Event emitter|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna få event emitter objectet | klart|
|4.A – class timeeditDAL|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna hämta data från timeeditApi:et |klart|
|4.B – class timeeditDAL|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna hämta cache data|klart|
|5 – timeLamp_moduels|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna ändra färg på lampor med hjälp av information från timeedit|klart|
|6 - Settings för krav 5|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en settings fil för modul krav 5.|Klar|
|7 - Nightmode|[1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall byta färgen på lamporna efter en vis tid.|klart|


**Slack Reader**

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|21|---|---|Klart|Beskrivning|---|---|3|
|22|---|---|Klart|Beskrivning|---|---|3|
|23|---|---|Klart|Beskrivning|---|---|3|
|24|---|---|Klart|Beskrivning|---|---|3|
|25|---|---|Klart|Beskrivning|---|---|3|

<u>Beroende utav riskerna (ID): [14](https://docs.google.com/document/d/1pk9Hyklit5oOOBuY1Gr7LZIAnfM7jvp9J0Z4yu8RKuk/edit?usp=sharing)<u/>

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1.A - Läsa chat|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna läsa av en slack chat i en föreläsnings sal|Slutfört|
|1.B - Läsa hashtags|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna läsa av specifika hashtags som i tur ska kunna skicka events till lamporna.|Slutfört|
|1.C - Display|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall visa meddelanden på en skärm i salen där föreläsningen hålls. |Klart|
|2 - Slack (bot)polis|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en slackbot som ser till så att chatterna för förläsnings salerna inte spammas för mycket. Hashtags som ska läsas av #!, #?, #I|Klart|
|2.1 - Slack Bot Reponse|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en bot som ska kunna svara på ett meddelande som innehåller #?, #! eller #I|Klar|

**Slack Reader Client**

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|26|---|---|Klart|Beskrivning|---|---|3|
|27|---|---|Klart|Beskrivning|---|---|3|
|28|---|---|Klart|Beskrivning|---|---|3|

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1. PC view|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en vy för en assistant för en föreläsning då denna person ska lätt kunna highlighta frågor och ha enkel kontrol över det som visas på TV-viewn|klart|
|2. TV view|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en vy för läraren som har föreläsning där hashtag meddelanden highlightas.|klart|
|3. Unik klient|[3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna ha olika views för olika föreläsningar då det kan vara 2 föreläsningar i 2 olika salar samtidigt.|klart|

***

### Låg Prio

**Närvaro klient**

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|29|----|----|Klart|Beskrivning|----|----|2|
|30|----|----|Klart|Beskrivning|----|----|2|
|31|----|----|Klart|Beskrivning|----|----|2|

<u>Beroende utav riskerna (ID): <u/>

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1.A - Display|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall visa alla registrerade via vårt IFTTT rest API och visa en profil bild av personen samt en div runt om den bilden med färg beroende på deras status, grön om de är närvarande, röd om de inte är närvarande.|Klar|
|1.B - Display|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall visa om en användare är i växjö så ska de få en gul bakgrundsfärg som status.|Klar|
|1.C CSS|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en CSS stylad klient.|Klar|


**IFTTT REST api**

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|32|----|----|Klart|Systemet skall ha ett unikt id för varje användare som vi kan identifiera dem med.|----|----|2|
|33|----|----|Klart|Systemet skall kunna ta emot en status (true/false) för varje användare som uppdaterar deras närvaro status.|----|----|2|
|34|----|----|Klart|Systemet skall ha en reset av alla statusar som ska ske dagligen.|----|----|2|
|35|----|----|Klart|Systemet skall kunna skicka data gällande närvaro för varje användare.|----|----|2|
|36|----|----|<strike>Klart|<strike>Systemet skall visa om en användare är bokad med en gul bakgrundsfärg.|----|----|<strike>3, 5, 10|
|37|----|----|Klart|Systemet skall kunna visa vilken sal en användare är bokad för under den tidsperioden den personen är bokad till den salen.|----|----|2|
|38|----|----|Klart|Systemet skall visa vilken stad en användare är i, då de kan vara i antingen Växjö eller Kalmar så ska de få en grön bakgrundsfärg när det är i Kalmar och en gul bakgrundsfärg när det är i Växjö.|----|----|2|
|39|----|----|Ej påbörjat|Systemet skall kunna göra en unik sökning på en lärares schema då det inte går efter namn då buggar sker om det skulle finnas 2 lärare med exakt samma namn.|----|----|2|

<u>Beroende utav riskerna (ID): [13](https://docs.google.com/document/d/1pk9Hyklit5oOOBuY1Gr7LZIAnfM7jvp9J0Z4yu8RKuk/edit?usp=sharing)<u/>

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 - ID|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha ett unikt id för varje användare som vi kan identifiera dem med.|Klart|
|1.1 - Status|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna ta emot en status (true/false) för varje användare som uppdaterar deras närvaro status.|Klar|
|1.2 - Reset|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en reset av alla statusar som ska ske dagligen.|Klar|
|2 - Skicka status|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna skicka data gällande närvaro för varje användare.|Klart|
|<strike>3 - Busy status|<strike>3, 5, 10|<strike>Systemet skall visa om en användare är bokad med en gul bakgrundsfärg.|<strike>Klar|
|3.1 - Sal|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna visa vilken sal en användare är bokad för under den tidsperioden den personen är bokad till den salen.|Klar|
|3.2 - Stad|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall visa vilken stad en användare är i, då de kan vara i antingen Växjö eller Kalmar så ska de få en grön bakgrundsfärg när det är i Kalmar och en gul bakgrundsfärg när det är i Växjö.|Klar|
|4 - (BUGG FIX) Unika schema söknignar|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall kunna göra en unik sökning på en lärares schema då det inte går efter namn då buggar sker om det skulle finnas 2 lärare med exakt samma namn.|Ej påbörjat|


### Beskrivning av krav
|ID|Beskrivning|
|---|----|
|1|Systemet skall kunna få en Philips hue lampa lysa i olika färger, ändra ljusstyrka och göra varnings blink.|
|2|Systemet skall styra lampan utifrån bokningar och föreläsningar.|
|<strike>3|<strike>Ej påbörjat|<strike>Lampan styrs även utifrån om live streamen skulle brytas|
|<strike>4|<strike>Lampan startas igen på morgonen på en satt tid|
|<strike>5|<strike>Efter ett visst klockslag (som inte ännu är bestämt) så ska lampan byta över till en mjukare färg. Detta ska ske efter klockan 5 och lampan går tillbaka till normalt läge vid 8 på morgonen.|
|6|Systemet skall ha ett ID på varje lampa.|
|7|Systemet skall kunna hämta data från TimeEdit med hjälp av en webbskrapa.|
|8|Systemet skall kunna läsa vilken typ av lampa det är.|
|9|Systemet skall kunna få ut ett lampId med hjälp av rum-ID|
|10|Systemet skall kunna få ut ett rum-ID med hjälp av lamp-ID|
|11|Systemet skall kunna köra en viss function vid en viss tid.|
|12|Systemet skall kunna köra en viss funktion vid en viss tid repeterat.|
|13|Systemet skall kunna "emitta" ett visst värde vid en viss tid.|
|14|Systemet skall kunna "emitta" ett visst värde vid en viss tid repeterat.|
|15|Systemet skall kunna få event emitter objektet.|
|16|Systemet skall kunna hämta data från timeeditApi:et.|
|17|Systemet skall kunna hämta cache data.|
|18|Systemet skall kunna ändra färg på lampor med hjälp av information från timeedit.|
|19|Systemet skall ha en settings fil för modul krav 5.|
|20|Systemet skall byta färgen på lamporna efter en vis tid.|
|21|Systemet skall kunna läsa av en slack chat i en föreläsnings sal.|
|22|Systemet skall kunna läsa av specifika hashtags som i tur ska kunna skicka events till lamporna.|
|23|Systemet skall visa meddelanden på en skärm i salen där föreläsningen hålls.|
|24|Systemet skall ha en slackbot som ser till så att chatterna för förläsnings salerna inte spammas för mycket. Hashtags som ska läsas av #!, #?, #I|
|25|Systemet skall ha en bot som ska kunna svara på ett meddelande som innehåller #?, #! eller #I.|
|26|Systemet skall ha en vy för en assistant för en föreläsning då denna person ska lätt kunna highlighta frågor och ha enkel kontrol över det som visas på TV-vyn.|
|27|Systemet skall ha en vy för läraren som har föreläsning där hashtag meddelanden highlightas.|
|28|Systemet skall kunna ha olika views för olika föreläsningar då det kan vara 2 föreläsningar i 2 olika salar samtidigt.|
|29|Systemet skall visa alla registrerade via vårt IFTTT rest API och visa en profil bild av personen samt en div runt om den bilden med färg beroende på deras status, grön om de är närvarande, röd om de inte är närvarande.|
|30|Systemet skall visa om en användare är i växjö så ska de få en gul bakgrundsfärg som status.|
|31|Systemet skall ha en CSS-stylad klient.|



### Uteslutna krav
Dessa krav har blivit uteslutna pga. uppdateringar om kund krav eller hur det hela ska funka.

**Blink lampan har blivit utesluten för att kunden vill nu istället ha en klientsida med statusar istället för en tavla med blink lampor på. (Skedde ur Iteration 3.)**

<strike>**Blink(1) mk2**</strike>

<strike><u>Beroende utav riskerna (ID): 9, 11</u></strike>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|<strike>1 – Lyser|<strike>Lampan ska kunna lysa i olika färger|<strike>Klart|
|<strike>2 – Hantering</strike>|<strike>Lampan styrs utifrån Slacks position hantering|<strike>Skrapat efter diskussion med kund|
|<strike>3 - Icke närvarande|<strike>Lampan lyser röd om personen den är länkad till inte är närvarande.|<strike>Ej påbörjat|
|<strike>4 – Start</strike>|<strike>Lampan startas igen på morgonen på en satt tid|<strike>Ej påbörjat|
|<strike>5 - ID|<strike>Lampan ska ha ett ID|<strike>Ej påbörjat|


**Adobe Connect har blivit uteslutet pga. uppdaterade kund krav då de använder flash och vår kund skrattade lite år idén att folk fortfarande kommer använda flash 2018 då detta projektet ska installeras.**

<strike>**Adobe Connect**

<strike><u>Beroende utav riskerna (ID): 10</u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|<strike>1 – Status av skärmdelning|<strike>Kunna läsa statusen av en skärmdelning på olika rum i adobe connect.|<strike>(forskning)Påbörjat|
|<strike>2 - Status av ljuddelning|<strike>Kunna läsa statusen av en ljuddelning på olika rum i adobe connect.|<strike>Ej påbörjat|


**Livecoding.tv har blivit stryket för att kunden har ändrat sig.**

**<strike>Livecoding.tv</strike>**

<u><strike>Beroende utav riskerna (ID): 12</strike></u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|<strike> 1 – Livecoding stream status|<strike>Läsa statusen av en föreläsnings stream på livecoding.tv med hjälp utav livecoding.tv's API|---|
| <strike>2.A - Läsa chatt|<strike>Läsa av meddelande ifrån chatten i en stream.|---|
|<strike> 2.B - Läsa hashtags|<strike>I de lästa meddelanderna så ska man kunna läsa av speciella hashtags som i tur ska ha effekt på lamporna.|---|



	