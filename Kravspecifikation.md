* Samtliga krav är beroende utav följande risker (ID): 2, 3, 4, 5, 6, 7.
* Samtliga baskrav länkar till visions-dokumentet där baskraven är sammanfattade på sidan 4.

##### [Hög Prio](./Kravspecifikation#h%C3%B6g-prio)<br />
* [Philips Hue](./Kravspecifikation#philips-hue)<br />
* [TimeEdit](./Kravspecifikation#timeedit)<br />
* [TimeLamp](./Kravspecifikation#timelamp)
* [Slack Reader](./Kravspecifikation#slack-reader)
* [Slack Reader Client](./Kravspecifikation#slack-reader-client)

##### [Låg Prio](./Kravspecifikation#l%C3%A5g-prio)
* [Närvaro klient](./Kravspecifikation#n%C3%A4rvaro-klient)
* [IFTTT REST-API](./Kravspecifikation#ifttt-rest-api)

##### [Beskrivning av krav](./Kravspecifikation#beskrivning-av-krav-1)
* [Philips Hue](./Kravspecifikation#philips-hue-1)
* [TimeEdit](./Kravspecifikation#timeedit-1)
* [TimeLamp](./Kravspecifikation#timelamp-1)
* [Slack Reader](./Kravspecifikation#slack-reader-1)
* [Slack Reader Client](./Kravspecifikation#slack-reader-client-1)
* [Närvaro klient](./Kravspecifikation#n%C3%A4rvaro-klient-1)
* [IFTTT REST-API](./Kravspecifikation#ifttt-rest-api-1)

##### [Uteslutna krav](./Kravspecifikation#uteslutna-krav-1)
* [Blink(1) mk2](./Kravspecifikation#blink1-mk2)
* [Adobe Connect](./Kravspecifikation#adobe-connect)
* [LiveCoding.tv](./Kravspecifikation#livecodingtv)


### Hög Prio

Man ska enkelt kunna lägga till och ta bort funktionalitet(moduler) ur systemet.   

#### Philips Hue

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|1|Lampfunktioner|[Baskrav 1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|1|[lightHandler tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#lighthandler)|hög||
|2|Bokningar/Föreläsningar|[Baskrav 1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|2|[timeLamp tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#timelamp)|hög|[Baskrav 4]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|
|<strike>3| <strike>Live stream|[Baskrav 1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|<strike>Ej påbörjat|<strike>3|---|hög||
|<strike>4|<strike>Närliggande bokningar|[Baskrav 1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|<strike>Ej påbörjat|<strike>4||hög||
|<strike>5|<strike>Passivt läge/Avstängning|[Baskrav 1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|<strike>Klart|<strike>5|---|hög||
|6| ID|[Baskrav 1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|6|---|hög||

[Till toppen](./Kravspecifikation#)

<u>Beroende utav riskerna (ID): [1, 8](https://docs.google.com/document/d/1pk9Hyklit5oOOBuY1Gr7LZIAnfM7jvp9J0Z4yu8RKuk/edit?usp=sharing)</u>

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 – Lyser|[1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Systemet skall kunna få en Philips hue lampa lysa i olika färger, ändra ljusstyrka och göra varnings blink.|Klar|
|2 – Bokningar/Föreläsningar|[1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Systemet skall styra lampan utifrån bokningar och föreläsningar.|Klar|
|<strike>3 - Live stream|<strike>1, 3, 6, 7|<strike>Lampan styrs även utifrån om live streamen skulle brytas|<strike>Ej påbörjat|
|<strike>4 – Närliggande bokningar|<strike>1, 3, 6, 7|<strike>Lampan startas igen på morgonen på en satt tid|<strike>Ej påbörjat|
|<strike>5 – Passivt läge/Avstängning|<strike>1, 3, 6, 7|<strike>Efter ett visst klockslag (som inte ännu är bestämt) så ska lampan byta över till en mjukare färg. Detta ska ske efter klockan 5 och lampan går tillbaka till normalt läge vid 8 på morgonen.|<strike>Klart|
|6 - ID|[1]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Systemet skall ha ett ID på varje lampa|Klar|


#### TimeEdit

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|7|TimeEdit Skrapa|[Baskrav 4](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[7](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeeditApi Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timeeditapi)|hög|-|

[Till toppen](./Kravspecifikation#)

<u>Beroende utav riskerna (ID): [1](https://docs.google.com/document/d/1pk9Hyklit5oOOBuY1Gr7LZIAnfM7jvp9J0Z4yu8RKuk/edit?usp=sharing)<u/>


#### TimeLamp

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|8|Class Settings|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[8](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|9|Class Settings|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[9](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|10|Class Settings|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[10](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|11|Class nodeSchedule|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[11](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|12|Class nodeSchedule|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[12](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|13|Class nodeSchedule|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[13](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|14|Class nodeSchedule|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[14](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|15|Class eventEmitter|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[15](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|16|Class timeeditDAL|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[16](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|[Baskrav 4](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|
|17|Class timeeditDAL|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[17](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|[Baskrav 4](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|
|18|timelamp_modules|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[18](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|[Baskrav 4](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|
|19|Settings för krav|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[19](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|-|
|20|Nightmode|[Baskrav 1](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[20](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[timeLamp Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#timelamp)|hög|[Baskrav 4](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|

[Till toppen](./Kravspecifikation#)

#### Slack Reader

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|---|---|---|---|---|---|---|---|
|21|ChannelListener|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[21](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#websockethandler)|Hög|---|
|22|MessageFiltering|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[22](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#messagehandler)|Hög|21|
|23|MessageFiltering|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[23](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#messagehandler)|Hög|21|
|24|MessageFiltering|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[24](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#messagehandler)|Hög|21|
|25|MessageFiltering|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[25](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#messagehandler)|Hög|21|
|40|CoolDownEffect|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[40](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#messagehandler)|Medel|22|
|41|Client EventEmitter|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[41](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#messagehandler)|Medel|22|
|42|SlackBot|[Baskrav 3]( https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?usp=sharing)|Klart|[42](./Kravspecifikation#slack-reader-1)|[Tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#messagehandler)|Medel|22|

[Till toppen](./Kravspecifikation#)

<u>Beroende utav riskerna (ID): [14](https://docs.google.com/document/d/1pk9Hyklit5oOOBuY1Gr7LZIAnfM7jvp9J0Z4yu8RKuk/edit?usp=sharing)<u/>


#### Slack Reader Client

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|26|Pc view|[Baskrav 3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[26](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[slack client Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#slack-client)|medel|3|
|27|Tv view|[Baskrav 3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[27](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[slack client Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#slack-client)|medel|3|
|28|Unik klient|[Baskrav 3](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit)|Klart|[28](https://github.com/TimeWarriors/Wiki/wiki/Kravspecifikation/#beskrivning-av-krav)|[slack client Tester](https://github.com/TimeWarriors/Wiki/wiki/tester#slack-client)|medel|3|

[Till toppen](./Kravspecifikation#)

***

### Låg Prio

#### Närvaro klient

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|29|----|----|Klart|Beskrivning|----|----|2|
|30|----|----|Klart|Beskrivning|----|----|2|
|31|----|----|Klart|Beskrivning|----|----|2|

[Till toppen](./Kravspecifikation#)

<u>Beroende utav riskerna (ID): <u/>

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1.A - Display|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall visa alla registrerade via vårt IFTTT rest API och visa en profil bild av personen samt en div runt om den bilden med färg beroende på deras status, grön om de är närvarande, röd om de inte är närvarande.|Klar|
|1.B - Display|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall visa om en användare är i växjö så ska de få en gul bakgrundsfärg som status.|Klar|
|1.C CSS|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Systemet skall ha en CSS stylad klient.|Klar|


#### IFTTT REST-API

|ID|Namn|Referenser|Status|Beskrivning|Referens till testfall|Prioritet|Beroenden till andra krav|
|----|----|----|----|---------------|----|----|----|
|32|ID|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Klart|32|[IFTTT Api tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#ifttt-rest-api)|Låg|---|
|33|Status|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Klart|33|[IFTTT Api tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#ifttt-rest-api)|Låg|32|
|34|Reset|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Klart|34|[IFTTT Api tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#ifttt-rest-api)|Låg|32|
|35|Skicka status|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Klart|35|[IFTTT Api tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#ifttt-rest-api)|Låg|32|
|<strike>36|<strike>Busy status|----|<strike>Klart|<strike>36|----|<strike>Låg|---|
|37|Sal|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Klart|37|[IFTTT Api tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#ifttt-rest-api)|Låg|32, 7|
|38|Stad|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Klart|38|[IFTTT Api tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#ifttt-rest-api)|Låg|32, 33|
|39|Unika schema sökning|[2](https://docs.google.com/document/d/1IzVl53oKG4wj9OqV1tPaRdSri43DbB9pY62O6d_LD1g/edit?pref=2&pli=1)|Klart|39|[IFTTT Api tester](https://github.com/TimeWarriors/Wiki/wiki/Tester#ifttt-rest-api)|Låg|32, 37|

[Till toppen](./Kravspecifikation#)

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

#### Philips Hue
|ID|Beskrivning|
|---|----|
|1|Systemet skall kunna få en Philips hue lampa lysa i olika färger, ändra ljusstyrka och göra varnings blink.|
|2|Systemet skall styra lampan utifrån bokningar och föreläsningar.|
|<strike>3|<strike>Lampan styrs även utifrån om live streamen skulle brytas<strike>|
|<strike>4|<strike>Lampan startas igen på morgonen på en satt tid|
|<strike>5|<strike>Efter ett visst klockslag (som inte ännu är bestämt) så ska lampan byta över till en mjukare färg. Detta ska ske efter klockan 5 och lampan går tillbaka till normalt läge vid 8 på morgonen.|
|6|Systemet skall ha ett ID på varje lampa.|

[Till toppen](./Kravspecifikation#)

#### TimeEdit
|ID|Beskrivning|
|---|----|
|7|Systemet skall kunna hämta data från TimeEdit med hjälp av en webbskrapa.|

[Till toppen](./Kravspecifikation#)

#### TimeLamp
|ID|Beskrivning|
|---|----|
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

[Till toppen](./Kravspecifikation#)

#### Slack Reader
|ID|Beskrivning|
|---|----|
|21|Systemet skall läsa av en eller flera specifika kursers tillhörande Slack-kanaler under föreläsningstid.|
|22|Systemet skall läsa av skickade meddelanden i realtid.|
|23|Systemet skall läsa av specifika hashtags som inkluderats i skickade meddelanden.|
|24|Systemet skall läsa av följande hashtags: #!, #?, #I.|
|25|Om ”#!” och/eller ”#?” har skickats skall systemet skicka events till en eller flera specifika Philips Hue-lampor.|
|40|Vid skickat event skall systemet initiera en ”cooldown”-effekt för specifik Philips Hue-lampa.|
|41| Systemet skall visa skickade meddelanden innehållandes ”#?” på en TV-skärm i salen där Slack-kanalens tillhörande föreläsning pågår.|
|42| Systemet skall ha en Slack-Bot vilken besvarar varje skickat meddelande innehållandes ett eller flera av följande hashtags: #!, #?, #I.|

[Till toppen](./Kravspecifikation#)

#### Slack Reader Client
|ID|Beskrivning|
|---|----|
|26|Systemet skall ha en vy för en assistant för en föreläsning då denna person ska lätt kunna highlighta frågor och ha enkel kontrol över det som visas på TV-vyn.|
|27|Systemet skall ha en vy för läraren som har föreläsning där hashtag meddelanden highlightas.|
|28|Systemet skall kunna ha olika views för olika föreläsningar då det kan vara 2 föreläsningar i 2 olika salar samtidigt.|

[Till toppen](./Kravspecifikation#)

#### Närvaro klient
|ID|Beskrivning|
|---|----|
|29|Systemet skall visa alla registrerade via vårt IFTTT rest API och visa en profil bild av personen samt en div runt om den bilden med färg beroende på deras status, grön om de är närvarande, röd om de inte är närvarande.|
|30|Systemet skall visa om en användare är i växjö så ska de få en gul bakgrundsfärg som status.|
|31|Systemet skall ha en CSS-stylad klient.|

[Till toppen](./Kravspecifikation#)

#### IFTTT REST-API
|ID|Beskrivning|
|---|----|
|32|Systemet skall ha ett unikt id för varje användare som vi kan identifiera dem med i en settingsfil.|
|33|Systemet skall kunna ta emot en status (true/false) för varje användare som uppdaterar deras närvaro status.|
|34|Systemet skall ha en reset av alla statusar som ska ske dagligen.|
|35|Systemet skall kunna skicka data gällande närvaro(publik data) för varje användare till en klient.|
|36|<strike>Systemet skall visa om en användare är bokad med en gul bakgrundsfärg.|
|37|Systemet skall kunna visa vilken sal en användare är bokad för under den tidsperioden den personen är bokad till den salen.|
|38|Systemet skall visa vilken stad en användare är i, då de kan vara i antingen Växjö eller Kalmar så ska de få en grön bakgrundsfärg när det är i Kalmar och en gul bakgrundsfärg när det är i Växjö.|
|39|Systemet skall kunna göra en unik sökning på en lärares schema då det inte går efter namn då buggar sker om det skulle finnas 2 lärare med exakt samma namn.|

[Till toppen](./Kravspecifikation#)



### Uteslutna krav
Dessa krav har blivit uteslutna pga. uppdateringar om kund krav eller hur det hela ska funka.

**Blink lampan har blivit utesluten för att kunden vill nu istället ha en klientsida med statusar istället för en tavla med blink lampor på. (Skedde ur Iteration 3.)**

####<strike>Blink(1) mk2</strike>

<strike><u>Beroende utav riskerna (ID): 9, 11</u></strike>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|<strike>1 – Lyser|<strike>Lampan ska kunna lysa i olika färger|<strike>Klart|
|<strike>2 – Hantering</strike>|<strike>Lampan styrs utifrån Slacks position hantering|<strike>Skrapat efter diskussion med kund|
|<strike>3 - Icke närvarande|<strike>Lampan lyser röd om personen den är länkad till inte är närvarande.|<strike>Ej påbörjat|
|<strike>4 – Start</strike>|<strike>Lampan startas igen på morgonen på en satt tid|<strike>Ej påbörjat|
|<strike>5 - ID|<strike>Lampan ska ha ett ID|<strike>Ej påbörjat|

[Till toppen](./Kravspecifikation#)


**Adobe Connect har blivit uteslutet pga. uppdaterade kund krav då de använder flash och vår kund skrattade lite år idén att folk fortfarande kommer använda flash 2018 då detta projektet ska installeras.**

####<strike>Adobe Connect</strike>

<strike><u>Beroende utav riskerna (ID): 10</u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|<strike>1 – Status av skärmdelning|<strike>Kunna läsa statusen av en skärmdelning på olika rum i adobe connect.|<strike>(forskning)Påbörjat|
|<strike>2 - Status av ljuddelning|<strike>Kunna läsa statusen av en ljuddelning på olika rum i adobe connect.|<strike>Ej påbörjat|

[Till toppen](./Kravspecifikation#)


**Livecoding.tv har blivit stryket för att kunden har ändrat sig.**

####<strike>Livecoding.tv</strike>

<u><strike>Beroende utav riskerna (ID): 12</strike></u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|<strike> 1 – Livecoding stream status|<strike>Läsa statusen av en föreläsnings stream på livecoding.tv med hjälp utav livecoding.tv's API|---|
| <strike>2.A - Läsa chatt|<strike>Läsa av meddelande ifrån chatten i en stream.|---|
|<strike> 2.B - Läsa hashtags|<strike>I de lästa meddelanderna så ska man kunna läsa av speciella hashtags som i tur ska ha effekt på lamporna.|---|

[Till toppen](./Kravspecifikation#)



	