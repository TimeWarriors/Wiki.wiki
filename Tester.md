Allt ska testas i slutet av iterationen.

Om det inte är specificerat i testerna så sker alla tester manuellt.

Om buggar upptäcks dokumenteras de via github issues och planeras in i nästa iterationsplan om de är stora.

**lightHandler**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-----|--------|-----------|----------:|-------|
|changeColor(lampId, r, g, b)|skickas en ny färg in så ska lampan byta färg|lampan byter färg|fungerar|2016-02-9|JT|
|changeColor(lampId, r, g, b, secondsToChange)|skickas en ny färg in och en parameter för hur lång tid det ska ta att ändra färg så ska lampan fadea färg över den specificerade tiden -------------------------------------------|lampan byter färg|fungerar|2016-02-09|JT|
|changeBrightness(lampId, brightness)|skickas en ny brightness(0-255) ska ljusstyrkan ändras|ljusstyrkan ändras. Denna funktion har även testats med en testkod som skriver ut resultatet i konsolen. Testkodens resultat var lyckat |fungerar|2016-02-18|JT|
|On(lampId, bool)|skickas lampId tillsammans med true/false så ska lampan sättas på eller av|lampan sätts på eller stängs av beroende på vad man skickar in. Denna funktion har även testats med en testkod som skriver ut resultatet i konsolen. Testkodens resultat var lyckat|fungerar|2016-02-18|JT|
|toggleWarning(lampId, bool, blinkrate(optional))|man sa kunna sätta igång och stänga av en varningsfunktion som gör att lampan pulserar/blinkar|lampan blinkar/pulserar och den går att stänga av med samma funktion|fungerar|2016-02-09|JT|
|setWarning(lampId, blinkrate, seconds)|man ska kunna sätta lampan på att pulsera/blinka under x antal sekunder.|lampan pulserar så snabbt och länge som specificerat|fungerar|2016-02-09|JT|
|changeColorWithHue(lampId, hue, secondsToChange)|Man ska kunna ändra färg på lampan med en hue kod.|Färgen ändras med med korrekt inparametrar. Denna funktion har även testats med en testkod som skriver ut resultatet i konsolen. Testkodens resultat var lyckat|fungerar|2016-02-18|JT|
|changeSaturation(lampId, saturation)|Man ska kunna ändra färgmättnaden|Färgmättnaden ändras korrekt. Denna funktion har även testats med en testkod som skriver ut resultatet i konsolen. Testkodens resultat var lyckat|fungerar|2016-02-18|JT|
**timeEditApi**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-----|--------|-----------|----------:|-------|
|getTodaysSchedule(id)|man får tillbaka dagens schema för det man specificerade |man får ett object med dagens schema|fungerar|2016-02-14|richard söderman|
|getSchedule(id)|man får tillbaka schemat för det man specificerade|man får ett object med dagens schema|fungerar|2016-02-14|richard söderman|
|search(id)|man söker på ett rum eller kurs eller något annat och man får tillbaka alla matchande resultat|man får tillbaka ett object innehållande resultatet man sökte på|fungerar|2016-02-14|richard söderman|
||||||

**live coding api**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-----|--------|-----------|----------:|-------|
||||||
||||||

**timeLamp**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-----|--------|-----------|----------:|-------|
||||||
||||||


**colorTimeConverter**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-----|--------|-----------|----------|-------|
|getColor(startTime, endTime, currentTime, startColor, endColor)|getColor returnerar ett hue-värde som är samma som om lampan har fadeat i x minuter|Testkod har skrivits som förväntar sig ett visst resultat från funktionen. Funktionen returnerar det förväntade resultatet och det fungerar därmed. Jag har även testat detta genom att jämföra den uträknade huekoden genom att fadea lampan över en timme och den andra inställd på att börja efter en halvtimme och ha en färg uträknad av funktionen. Jag märker ingen skillnad på de olika färgerna när den första lampan har kört i en halvtimme och då fadeat över till en annan färg. De fadear sedan över tillsammans till den slutgiltiga färgen.|fungerar|2016-02-12|JT|

**IFTTT REST api**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-------|--------|-----------|----------|-------|
|app.post('/update/:id/:presence', function(req, res)...|(Detta testet körs inte manuellt utan har ett test script som gör ett test anrop.)Det förväntade resultatet är att presence statuesen får sitt motsatta värde (true/ false) beroende på vad som redan står i .json filen.|Med ny kod så är det en bugg med socket emit.|Fungerar inte|19/2|LW|
|app.post('/update/:id/:presence', function(req, res)...|(Detta testet körs inte manuellt utan har ett test script som gör ett test anrop.) Testet går ut på att se vad som händer när en variabel i public_data objektet inte finns där den ska finnas.|Inte testat ännu.|
|Ändra färg på bakgrund på respektive div-tag|Att en specifik div-tag ska visa grönt om den är true & röd om den är false|Stämmer överens med förväntningarna|Klar|2016-02-15|MS|
|-----|-------|--------|-----------|----------|-------|