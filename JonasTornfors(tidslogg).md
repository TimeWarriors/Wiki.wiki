#Iteration 0 (6h 15m)
|Krav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||19/1|Fick grupperna, kontaktuppgifterna och haft diskussion i gruppen om roller och vad vi tror ska göras. |9:15-11:15|
||20/1|Första möte med Johan om vad det är han vill ha gjort och diskussioner om andra eventuella ideér.|8:15-9:00|
||20/1|Möte med gruppen. Diskussion om hur vi ska lägga upp det och slutgiltigt vilka roller vi ska ha nu i början. Diskuterade även om eventuella problem och risker och vad vi tror kommer bli svårast. Samt kollat lite på philips hues API dokumentation|9:00-11:00|
||21/1|Risklista påbörjad, projektplan påbörjad, läste igenom nästa veckas iterationsplan som Lucas skrev och haft diskussion om planerna inför nästa vecka med gruppen.|13:00-14:34|
||24/1|Läst projektrapporter från förra året|21:30-22:00|	
||…|…|…|
|||Summa|6h 15m|
|||Tid totalt i projektet|6h 15m|

***
#Iteration 1 (12h 45m sammanlagt: 19h) 
|Krav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||25/1|handledarmöte|9:15-9:45|
||25/1|Delat upp våra tidsloggar. Visionen gjord och redo för att visa för kunden|9:45-11:00|
||25/1|Richard gick igenom en idé och exempelkod om hur vi skulle kunna göra. Utökat risklistan|11:00-12:00|	
||25/1|Kollat på johns föreläsningar om node samt utifrån dessa testat på att använda promises istället för att nästla callback funktioner|15:15-16:45|
||27/1|Påbörjat kravspecifikationen med Anton och Lucas|11:07-11:37|
||29/1|Möte med gruppen ang. vad man kom fram till under kundmötet|12:15-12:45|
|Blink(1) mk2 - 1|29/1|Försökt få igång blinken på skolans dator. Använde mig av en virtuell maskin som jag fått till en tidigare kurs och fick igång lampan ett tag men den kopplades ifrån hela tiden och gjorde det omöjligt att testa mot.|12:45-15:30|
||29/1|Lånat en dator av min far som jag kan installera allt jag behöver på. Kommer köra på den datorn och har helt givit upp på skolans datorer. Installerat alla program och moduler som för tillfället behövs för projektet.|16:30-18:15|
|Blink(1) mk2 - 1|30/1|Kodat mot blink(1) lampan. Läst igenom dokumentation kring blink(1). Hjälpt andra installera de program och moduler som krävs för att jobba mot blink(1)|12:15-15:30|
||…|…|…|
|||Summa|12h 45m|
|||Tid totalt i projektet|19h|

***
#Iteration 2 (20h 15m sammanlagt 39h 15m) 
|Krav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||1/2|handledarmöte|9:15-9:45|
||1/2|Ny layout på min tidslogg då handledaren tyckte att alla i gruppen skulle ha ungefär likadana. Vi har utvecklat vår risklista och lagt till id'n på dem för att man ska kunna länka ihop det man gjort med en risk eller ett krav|9:45-10:15|
||1/2|Skrivit use cases. Även försökt hjälpa Anton att köra blinken på sin dator med node. Efter en bra stunds försökande så fick vi inte paketen att installera korrekt på hans dator så vi gav upp och han får därmed koda annat som inte kräver paket som kräver att man kompilerar kod på sin egen dator innan det används.|10:15-12:15|
|Philips Hue - 1|1/2|Fortsatt på wrappern till lamporna - lighthandler|12:15-13:00|
||1/2|Skapat en varningsblink i lighthandler. Bara för blinken för tillfället dock|13:00-13:45|
||2/2|Nu fått lamporna till philips hue. Jag och Mathias skapade användare åt oss och började testa lite olika funktioner med debuggern. |10:00-13:00|
|Philips Hue - 1|2/2|Vi kan nu stänga av och ändra färg på en hue lampa genom vår kod. Fick lägga till en konvertering från rbg till xy för att kunna ändra färg på lampan med rgb. |13:00-14:30|
|Philips Hue - 1|2/2|Fixade en funktionen getHueLamps som kraschade. Den returnerar fortfarande ingenting dock utan loggar bara alla lampor i konsollen. Har även testat alla funktioner vi skapat för att försäkra mig om att allt fungerar. |14:30-15:30|
|Philips Hue - 1|3/2|Funktion för att ändra brightness. Har även med Mathias försökt lista ut hur ID nummer när man tar bort en lampa och installerar en ny(de behåller sina ID nummer så att tar man bort 1 i en lista med 1,2,3 så är 2 och 3 kvar. Lägger man sedan tillbaka lampan så får den då idt 4).|11:30-12:15|
|Philips Hue - 1, Blink(1) mk2 - 1|3/2|Jag och Mathias har kollat om man kan lätt skapa patterns i philips hues api. Vi kollade även om det gick ändra brightness på blink lampan. Hittade inget speciellt användbart för något av dem.|12:15-13:00|
|Philips Hue - 1|3/2|Fixat varningsblink/ljus för Huen. Vi valde även att ta bort varningsblinken för blink(1) då det antagligen inte är något som kommer användas |13:00-14:30|
|Philips Hue - 1|3/2|Tog bort testkod ur vårt huvudscript i lighthandler och la det i en exempelkod. Gjorde om våra functions till prototype functions. Ändrade varningsfunktionen så att den tar en bool som specificerar om den ska vara igång eller inte. Bytte alla var till let för att vara konsekvent|14:30-16:00|
||4/2|Förberedelse inför morgondagens redovisning. Ppt och exempelkod|12:00-13:00|
||5/2|Haft redovisning för inception och även kollat på ett par redovisningar. |8:30-9:45|
||5/2|Har tillsammans med alla i gruppen förutom Anton skrivit vår peer review för grupp 0. Vi har även uppdaterat vår wiki och dokumentation ytterligare. |10:00-13:30|
|…|…|…|…|
|||Summa|20h 15m|
|||Tid totalt i projektet|39h 15m|