Vi har delat upp oss i 2 arbetsgrupper nu i början för att ta hand om 2 viktiga fronter            som MÅSTE fixas innan vi väl kan sätta igång med den saftiga biten.

Eftersom vi har lite frågor om hur det var tänkt med blink(1) lampan så sätter vi den 
delen på vänt listan eftersom vi anser att Philips lampan har större och viktigare 
funktionalitet i projektet.
Dessa frågor om blink(1) lampan ska tas upp under veckans kundmöte.

Som sagt tidigare så är att kunna hämta ut tiden och kunna ändra ljusen på lamporna 
viktigt för att utan de 2 delarna så kan vi inte redigt göra så mycket som väl kan 
testas.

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
|5 – Passivt läge/Avstängning|Lampan lyser grönt om klockan inte är efter en viss tid och salen är ledig|Ej påbörjat|
|6 - ID|Lampan ska ha ett ID|Ej påbörjat|

**Adobe Connect**

<u>Beroende utav riskerna (ID): 10</u>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1 – Status av skärmdelning|Kunna läsa statusen av en skärmdelning på olika rum i adobe connect.|(forskning)Påbörjat|
|2 - Status av ljuddelning|Kunna läsa statusen av en ljuddelning på olika rum i adobe connect.|Ej påbörjat|


**Time Edit**

<u>Beroende utav riskerna (ID): 1<u/>

|Krav|Beskrivning|Status|
|----|-------|------|----------:|----------:|
|1.A – TimeEdit API|Använda TimeEdit API för att kunna hämta ut schema tider.|---|
|1.B - TimeEdit Skrapa|Bygga en webbskrapa i fall vi inte kan använda TimeEdit's API|---|
	