Allt ska testas i slutet av iterationen.

Om det inte är specificerat i testerna så sker alla tester manuellt.

Om buggar upptäcks dokumenteras de via github issues och planeras in i nästa iterationsplan om de är stora.

##lightHandler

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. changeColor(lampId, r, g, b)|Fungerar|2016-02-09|JT|
|2. changeBrightness(lampId, brightness)|Fungerar|2016-02-26|JT|
|3. On(lampId, bool)|Fungerar|2016-02-18|JT|
|4. toggleWarning(lampId, bool, blinkrate)|Fungerar|2016-02-09|JT|
|5. setWarning(lampId, blinkrate, seconds, hue)|Fungerar|2016-02-22|JT|
|6. changeColorWithHue(lampId, hue, secondsToChange) |Fungerar|2016-02-26|JT|
|7. changeSaturation(lampId, saturation) |Fungerar|2016-02-26|JT|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
|1. changeColor(lampId, r, g, b,secondsToChange)|skickas en ny färg in så ska lampan byta. Lampan ska även byta färg över den specificerade tiden|lampan byter färg över den tid man angett|
|2. changeBrightness(lampId, brightness)|skickas en ny brightness(0-255) ska ljusstyrkan ändras|ljusstyrkan ändras. Denna funktion testas även mot en testkod skriven med mocha. Testkodens resultat var lyckat |
|3. On(lampId, bool)|skickas lampId tillsammans med true/false så ska lampan sättas på eller av|lampan sätts på eller stängs av beroende på vad man skickar in. Denna funktion har även testats med en testkod som skriver ut resultatet i konsolen. Testkodens resultat var lyckat|
|4. toggleWarning(lampId, bool, blinkrate(optional))|man sa kunna sätta igång och stänga av en varningsfunktion som gör att lampan pulserar/blinkar|lampan blinkar/pulserar och den går att stänga av med samma funktion|fungerar|2016-02-09|JT|
|5. setWarning(lampId, blinkrate, seconds, hue)|man ska kunna sätta lampan på att pulsera/blinka under x antal sekunder. Den ska blinka i den hue man anger för att sedan byta tillbaka|lampan pulserar så snabbt, länge och i den färg som man specificerat och byter sedan tillbaka till korrekt färg|
|6. changeColorWithHue(lampId, hue, secondsToChange)|Man ska kunna ändra färg på lampan med en hue kod.|Färgen ändras med med korrekt inparametrar. Denna funktion har testats med en testkod skriven i mocha. |
|7. changeSaturation(lampId, saturation)|Man ska kunna ändra färgmättnaden|Färgmättnaden ändras korrekt. Denna funktion testas med testkod skriven med mocha. Testkodens resultat var lyckat|

***

##timeEditApi

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. getTodaysSchedule(id) |fungerar|2016-02-14|richard söderman|
|2. getSchedule(id) |rungerar|2016-02-14|richard söderman|
|3. search(id) |fungerar|2016-02-14|richard söderman|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|--------|
|1. getTodaysSchedule(id)|man får tillbaka dagens schema för det man specificerade |man får ett object med dagens schema|
|2. getSchedule(id)|man får tillbaka schemat för det man specificerade|man får ett object med dagens schema|
|3. search(id)|man söker på ett rum eller kurs eller något annat och man får tillbaka alla matchande resultat|man får tillbaka ett object innehållande resultatet man sökte på|
||||


##timeLamp

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|||||

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
||||



##colorTimeConverter

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. getColor(startTime, endTime, currentTime, startColor, endColor)|fungerar|2016-02-22|JT|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-----|--------|-----------|----------|-------|
|1. getColor(startTime, endTime, currentTime, startColor, endColor)|getColor returnerar ett hue-värde som är samma som om lampan har fadeat i x minuter|Ett mocha-test har skrivit för att kolla så att funktionen returnerar ett förväntat värde. Jag har även testat detta genom att jämföra den uträknade huekoden genom att fadea lampan över en timme och den andra inställd på att börja efter en halvtimme och ha en färg uträknad av funktionen. Jag märker ingen skillnad på de olika färgerna när den första lampan har kört i en halvtimme och då fadeat över till en annan färg. De fadear sedan över tillsammans till den slutgiltiga färgen.|fungerar|2016-02-22|JT|

##IFTTT REST api

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. app.post('/update/:id/:presence', function(req, res)...|Fungerar ej|2016-02-19|LW|
|2. app.post('/update/:id/:presence', function(req, res)...|ej testad|||
|3. Ändra färg på bakgrund på respektive div-tag|Fungerar|2016-02-15|MS|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-------|--------|
|1. app.post('/update/:id/:presence', function(req, res)...|(Detta testet körs inte manuellt utan har ett test script som gör ett test anrop.)Det förväntade resultatet är att presence statuesen får sitt motsatta värde (true/ false) beroende på vad som redan står i .json filen.|Med ny kod så är det en bugg med socket emit.|
|2. app.post('/update/:id/:presence', function(req, res)...|(Detta testet körs inte manuellt utan har ett test script som gör ett test anrop.) Testet går ut på att se vad som händer när en variabel i public_data objektet inte finns där den ska finnas.|Inte testat ännu.|
|3. Ändra färg på bakgrund på respektive div-tag|Att en specifik div-tag ska visa grönt om den är true & röd om den är false|Stämmer överens med förväntningarna|
|-----|-------|--------|