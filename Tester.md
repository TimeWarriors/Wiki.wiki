**lightHandler**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|
|-----|-----|--------|-----------|----------:|
|changeColor()|skickas en ny färg in så ska lampan byta färg|lampan byter färg|fungerar|2016-02-5|
|changeBrightness()|skickas en ny brightness(0-255) ska ljusstyrkan ändras|ljusstyrkan ändras|fungerar|2016-02-5|
|turnOff()|skickas lampId tillsammans med true/false så ska lampan sättas på eller av|lampan sätts på eller stängs av beroende på vad man skickar in|fungerar|2016-02-5|
|toggleWarning()|man sa kunna sätta igång och stänga av en varningsfunktion som gör att lampan pulserar/blinkar|lampan blinkar/pulserar och den går att stänga av med samma funktion|fungerar|2016-02-5|