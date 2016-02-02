* Krav som är noterade med ".A", ".B" etc. är krav där endast en utav av dem behövs uppfyllas för att kunna få önskad funktionalitetet. De prioriteras i bokstavsordning beroende på hur effektiv lösningen är.

* ALLA krav är beroende utav riskerna (ID): 2, 3, 4, 5, 6, 7

**Blink(1) mk2**

<u>Beroende utav riskerna (ID): 9, 11</u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 – Lyser|Lampan ska kunna lysa i olika färger|Klart|
|2 – Hantering|Lampan styrs utifrån Slacks position hantering|Ej påbörjat|
|3 - Avstängning|Lampan stängs av om personen inte är närvarande och klockan är efter en viss tid|Ej påbörjat|
|4 – Start|Lampan startas igen på morgonen på en satt tid|Ej påbörjat|
|5 - ID|Lampan ska ha ett ID|Ej påbörjat|

**Philips hue**

<u>Beroende utav riskerna (ID): 1, 8</u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 – Lyser|Lampan ska kunna lysa i olika färger|Ej påbörjat|
|2 – Bokningar/Föreläsningar|Lampan styrs utifrån bokningar och föreläsningar|Ej påbörjat|
|3 - Live stream|Lampan styrs även utifrån om live streamen skulle brytas|Ej påbörjat|
|4 – Närliggande bokningar|Lampan startas igen på morgonen på en satt tid|Ej påbörjat|
|5 – Passivt läge/Avstängning|Efter ett visst klock slag (som inte ännu är bestämt) så ska lampan byta över till en mjukare färg. Detta ska ske efter klockan 5 och lampan går tillbaka till normalt läge vid 8 på morgonen.|Ej påbörjat|
|6 - ID|Lampan ska ha ett ID|Ej påbörjat|

**Adobe Connect**

<u>Beroende utav riskerna (ID): 10</u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 – Status av skärmdelning|Kunna läsa statusen av en skärmdelning på olika rum i adobe connect.|(forskning)Påbörjat|
|2 - Status av ljuddelning|Kunna läsa statusen av en ljuddelning på olika rum i adobe connect.|Ej påbörjat|


**Livecoding.tv**

<u>Beroende utav riskerna (ID): 12</u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 – Livecoding stream status|Läsa statusen av en föreläsnigns stream på livecoding.tv med hjälp utav livecoding.tv's API|---|


**TimeEdit**

<u>Beroende utav riskerna (ID): 1<u/>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|<strike>1.A – TimeEdit API</strike>|<strike>Använda TimeEdit API för att kunna hämta ut schema tider.</strike>|SCRAPPED. 1.B UTFÖRS ISTÄLLET|
|1.B - TimeEdit Skrapa|Bygga en webbskrapa i fall vi inte kan använda TimeEdit's API|Klart|


**TimeLamp**

|Krav|Baskrav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1.A – class Settings |6| Man ska kunna få ut vilken typ av lampa det är | påbörjat 1/2 |
|1.B – class Settings |6| Man ska kunna få ut ett lampId med hjälp av rumId |---|
|1.B – class Settings |6| Man ska kunna få ut ett rumId med hjälp av lampId |---|
|2.A – class Node Schedule|1, 2| Man ska kunna köra en viss function vid en viss tid | klart |
|2.B – class Node Schedule|1, 2| Man ska kunna köra en viss function vid en viss tid repeterat | klart |
|2.C – class Node Schedule|1, 2| Man ska kunna "emitta" ett visst värde vid en viss tid | klart |
|2.D – class Node Schedule|1, 2| Man ska kunna "emitta" ett visst värde vid en viss tid repeterat | klart |
|3 – class Event emitter|1, 2| Man ska kunna få event emitter objectet | klart|
|4 – class Module Loader|7| Man ska kunna köra egna moduler |påbörjat|
|5.A – class timeeditDAL|3| Man ska kunna hämta data från timeeditApi:et |klart|
|5.B – class timeeditDAL|3| Man ska kunna hämta cache data|klart|

	