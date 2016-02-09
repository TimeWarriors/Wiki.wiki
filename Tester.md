Allt ska testas i slutet av iterationen.

Om det inte är specificerat i testerna så sker alla tester manuellt.

Om buggar upptäcks dokumenteras de och läggs in nästa iterationsplan.

**lightHandler**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|
|-----|-----|--------|-----------|----------:|
|changeColor(lampId, r, g, b)|skickas en ny färg in så ska lampan byta färg|lampan byter färg|fungerar|2016-02-9|
|changeColor(lampId, r, g, b, secondsToChange)|skickas en ny färg in och en parameter för hur lång tid det ska ta att ändra färg så ska lampan fadea färg över den specificerade tiden|lampan byter färg|fungerar|2016-02-09|
|changeBrightness(lampId, brightness)|skickas en ny brightness(0-255) ska ljusstyrkan ändras|ljusstyrkan ändras|fungerar|2016-02-09|
|On(lampId, bool)|skickas lampId tillsammans med true/false så ska lampan sättas på eller av|lampan sätts på eller stängs av beroende på vad man skickar in|fungerar|2016-02-09|
|toggleWarning(lampId, bool, blinkrate(optional))|man sa kunna sätta igång och stänga av en varningsfunktion som gör att lampan pulserar/blinkar|lampan blinkar/pulserar och den går att stänga av med samma funktion|fungerar|2016-02-09|
|setWarning(lampId, blinkrate, seconds)|man ska kunna sätta lampan på att pulsera/blinka under x antal sekunder.|lampan pulserar/blinkar i x antal sekunder och slutar sedan att pulsera/blinka|lampan pulserar så snabbt och länge som specificerat|fungerar|2016-02-09|

**timeEditApi**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|
|-----|-----|--------|-----------|----------:|
||||||
||||||

**live coding api**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|
|-----|-----|--------|-----------|----------:|
|getTodaysRoomSchedule(roomId)|man får tillbaka dagens schema för rummet man specificerade |man får ett object med dagens schema|fungerar|2016-02-08|
|getRoomSchedule(roomId)|man får tillbaka schemat för rummet man specificerade|man får ett object med dagens schema|fungerar|2016-02-08|

**timeLamp**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|
|-----|-----|--------|-----------|----------:|
||||||
||||||
