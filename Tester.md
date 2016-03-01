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
|1. getColor(startTime, endTime, currentTime, startColor, endColor)|getColor returnerar ett hue-värde som är samma som om lampan har fadeat i x minuter|Ett mocha-test har skrivit för att kolla så att funktionen returnerar ett förväntat värde. Testet lyckas|fungerar|2016-02-22|JT|

##IFTTT REST api

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. app.post('/update/:id/:city/:presence', function(req, res)...|Fungerar|2016-03-01|LW|
|2. app.get('/', function(req, res)...|Fungerar|2016-03-01|LW|
|3. app.get("/userData", function(req, res)...|EJ TESTAT|||
|4. Ändra färg på bakgrund på respektive div-tag|Fungerar|2016-02-15|MS|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-------|--------|
|1.|(Enhetstest) Vid inskickning av korrekta parametrar så ska användaren läggas till i en kö|När ett korrekt id skickas in så läggs användaren in i kön.|
|1.|(Enhetstest) Vid inskickning av felaktiga parametrar så ska användaren inte läggas till i kön.|När ett felaktigt id skickas in så läggs användaren inte till i kön.|
|2.|(Enhetstest) Vid en get av sidan så ska statusenkoden vara 200|När en get körs av klienten så är statuskoden 200|
|3.|(Enhetstest) Vid en get av denna URL:en så ska en array skickas tillbaka som innehåller objeckt|EJ TESTAT|
|4. Ändra färg på bakgrund på respektive div-tag|Att en specifik div-tag ska visa grönt om den är true & röd om den är false|Stämmer överens med förväntningarna|