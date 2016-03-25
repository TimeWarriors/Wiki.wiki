#Iteration 0 (6h 15m)
|Baskrav|Datum|Beskrivning|Tid|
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
#Iteration 1 (12h 45m) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||25/1|handledarmöte|9:15-9:45|
||25/1|Delat upp våra tidsloggar. Visionen gjord och redo för att visa för kunden|9:45-11:00|
||25/1|Richard gick igenom en idé och exempelkod om hur vi skulle kunna göra. Utökat risklistan|11:00-12:00|	
||25/1|Kollat på johns föreläsningar om node samt utifrån dessa testat på att använda promises istället för att nästla callback funktioner|15:15-16:45|
||27/1|Påbörjat kravspecifikationen med Anton och Lucas|11:07-11:37|
||29/1|Möte med gruppen ang. vad man kom fram till under kundmötet|12:15-12:45|
|(Blink(1) mk2 - 1)|29/1|Försökt få igång blinken på skolans dator. Använde mig av en virtuell maskin som jag fått till en tidigare kurs och fick igång lampan ett tag men den kopplades ifrån hela tiden och gjorde det omöjligt att testa mot.|12:45-15:30|
||29/1|Lånat en dator av min far som jag kan installera allt jag behöver på. Kommer köra på den datorn och har helt givit upp på skolans datorer. Installerat alla program och moduler som för tillfället behövs för projektet.|16:30-18:15|
|(Blink(1) mk2 - 1)|30/1|Kodat mot blink(1) lampan. Läst igenom dokumentation kring blink(1). Hjälpt andra installera de program och moduler som krävs för att jobba mot blink(1)|12:15-15:30|
||…|…|…|
|||Summa|12h 45m|
|||Tid totalt i projektet|19h|

***
#Iteration 2 (20h 15m) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||1/2|handledarmöte|9:15-9:45|
||1/2|Ny layout på min tidslogg då handledaren tyckte att alla i gruppen skulle ha ungefär likadana. Vi har utvecklat vår risklista och lagt till id'n på dem för att man ska kunna länka ihop det man gjort med en risk eller ett krav|9:45-10:15|
||1/2|Skrivit use cases. Även försökt hjälpa Anton att köra blinken på sin dator med node. Efter en bra stunds försökande så fick vi inte paketen att installera korrekt på hans dator så vi gav upp och han får därmed koda annat som inte kräver paket som kräver att man kompilerar kod på sin egen dator innan det används.|10:15-12:15|
|1|1/2|Fortsatt på wrappern till lamporna - lighthandler|12:15-13:00|
||1/2|Skapat en varningsblink i lighthandler. Bara för blinken för tillfället dock|13:00-13:45|
||2/2|Nu fått lamporna till philips hue. Jag och Mathias skapade användare åt oss och började testa lite olika funktioner med debuggern. |10:00-13:00|
|1|2/2|Vi kan nu stänga av och ändra färg på en hue lampa genom vår kod. Fick lägga till en konvertering från rbg till xy för att kunna ändra färg på lampan med rgb. |13:00-14:30|
|1|2/2|Fixade en funktionen getHueLamps som kraschade. Den returnerar fortfarande ingenting dock utan loggar bara alla lampor i konsollen. Har även testat alla funktioner vi skapat för att försäkra mig om att allt fungerar. |14:30-15:30|
|1|3/2|Funktion för att ändra brightness. Har även med Mathias försökt lista ut hur ID nummer när man tar bort en lampa och installerar en ny(de behåller sina ID nummer så att tar man bort 1 i en lista med 1,2,3 så är 2 och 3 kvar. Lägger man sedan tillbaka lampan så får den då idt 4).|11:30-12:15|
|1, (Blink(1) mk2 - 1)|3/2|Jag och Mathias har kollat om man kan lätt skapa patterns i philips hues api. Vi kollade även om det gick ändra brightness på blink lampan. Hittade inget speciellt användbart för något av dem.|12:15-13:00|
|1|3/2|Fixat varningsblink/ljus för Huen. Vi valde även att ta bort varningsblinken för blink(1) då det antagligen inte är något som kommer användas |13:00-14:30|
|1|3/2|Tog bort testkod ur vårt huvudscript i lighthandler och la det i en exempelkod. Gjorde om våra functions till prototype functions. Ändrade varningsfunktionen så att den tar en bool som specificerar om den ska vara igång eller inte. Bytte alla var till let för att vara konsekvent|14:30-16:00|
||4/2|Förberedelse inför morgondagens redovisning. Ppt och exempelkod|12:00-13:00|
||5/2|Haft redovisning för inception och även kollat på ett par redovisningar. |8:30-9:45|
||5/2|Har tillsammans med alla i gruppen förutom Anton skrivit vår peer review för grupp 0. Vi har även uppdaterat vår wiki och dokumentation ytterligare. |10:00-13:30|
|…|…|…|…|
|||Summa|20h 15m|
|||Tid totalt i projektet|39h 15m|

***
#Iteration 3 (17h) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||8/2|handledarmöte|9:15-9:30(15m)|
||8/2|flyttade över lighthandler till timelamp. Diskutterat ifttt rest api med Lucas. Försökt hitta om man kan hitta status på en connect stream, men precis som för Lucas och Wictor så hittar jag inte mycket om det.|9:30-13:15(3h 45m)|
||9/2|Gruppmöte om vad som sades under kundmötet|11:00-11:40(40m)|
|1|9/2|transitiontime behöver nu skickas in när man ändrar färg på philips hue lampan. Detta för en snyggare fade. |11:40-12:00(20m)|
|1|9/2|Efter att ha fått två lampor att testa mot samtidigt istället för bara en så har jag upptäckt en bugg med mina intervals i lightHandlern(specifikt i varningsblink-funktionen) denna har jag nu åtgärdat. Även skapat lite testkod och testat allt eftersom kunden ska komma och kolla på vad vi har gjort|13:00-15:00(2h)|
||9/2|Johan och Jacob har nu varit här och diskuterat med oss om hur saker och ting ska göras. Vi ha bollat ideér lite fram och tillbaka och vi har kommit fram till att vi ska slopa att försöka bygga mot connect-streamen och istället lägga fokus på livecoding och lnu live. Vi vet nu också att vi inte ska ha några blink lampor för status på läraren och gruppen kände därför att den inte var något viktigt att lägga fokus på då. Tog därför bort koden mot blink i lighthandler för att den blir onödig och tar onödig plats om den inte används.|15:15-16:00(45m)|
||10/2|kollat lite på kalturas api(för lnu live). Får via deras debug sida ut om en stream är online eller ej men förstår inte hur detta ska läggas över till vår kod. Hittar frameworket men hittar inte hur man använder det|13:45-14:15(30m)|
||11/2|Vi har upptäckt en bugg som kommer ske när två block på schemat ligger nära varandra. Jag har tänkt ut ett sätt som på papper verkar fungera(uträkning för rgb) som kan motarbeta detta|10:15-12:15(2h)|
||11/2|Ovanstående lösning fungerade inte. Kom på ett annat sätt som fungerade bättre men färgerna stämde inte riktigt överens när man testade över en längre period så det fick också slopas. Jag, Mathias och Richard diskuterar problemet.|12:30-14:45(2h 15m)|
||11/2|Gjorde en ny funktion i lightHandler som ändrar färg på lampan med en hue-kod istället som är native till philips hue lampan. Detta verkar lösa vårt problem. Det var antagligen något i vår rgb till xy konvertering som inte stämde överens till 100% och därför orsakade problem|14:45-14:45(1h)|
||11/2|Hjälpte Lucas med strukturen för ifttt-api:t|16:00-16:15(15m)|
||12/2|Möte med gruppen. Vad har gjorts och vad behöver göras|11:40-12:25(45m)|
||12/2|nytt script för att hämta vad det ska vara för färg när det är x minuter kvar till nästa block på schemat. Många olika uträkningar har gjorts och vi verkar nu fått fram en som fungerar. Testat så att det fungerar ganska mycket|13:15-15:30(2h 15m)|
||13/2|Uppdaterat testdokumentation.|15:00-15:15(15m)|
||14/2|Lucas och jag har uppdaterat dokumentation och även påbörjat nästa veckas iterationsplan. Vi behöver andras input om tidsestimering|19:00-20:00(1h)|
|…|…|…|…|
|||Summa|17|
|||Tid totalt i projektet|56h 15m|

***
#Iteration 4 (21h 45m) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||15/2|handledarmöte|9:15-9:45(30m)|
||15/2|skrev tester mot lighthandler som kollar så att changeBrightness, changeColorWithHue och On fungerar som de ska. Även skrivit ett litet test mot colorTimeConverter som kollar att uträkningen sker korrekt.|9:45-13:45(4h)|
|2|15/2|Fixade appen do i mobilen för att testa mot Lucas och Mathias ifttt klient och api. Vi fann en bugg på klient sidan som beror på att divarna har samma div tagg och färgen ändras då inte på korrekt användare.|13:45-14:30(45m)|
|2 |15/2|Mathias och jag fixade i ordning div-taggarna så att ovan nämnd bugg inte längre sker. La till fler klasser för css.|14:30-15:00(30m)|
|2 |15/2|css för klient-sidan|15:40-17:10(1h 30m)|
||16/2|genomgång av kundmöte. Att läsa av streams ska inte längre användas. Istället ska slack användas.|10:00-11:00(1h)|
||16/2|Mer css för ifttt klienten med Mathias. Lagt till en saturation funktion i lighthandler då lampans saturation sänks när man fysiskt stänger av den. Testat färgerna på lampan.|12:00-15:30(3h 30m)|
||18/2|1) Ändrade med gruppen vår iterationsplan utifrån nya krav och förberett oss för presentationen imorgon. 2) La till ett test för saturation i testkoden för lighthandler. Pga att man gör anrop mot huben så kan testerna ge fel resultat fixade det därför med fula timers... vi kom därför fram till att vi ska använda något ramverk för tester istället för att det ska bli mycket lättare. 3) setWarning i lighthandler tar nu en färg som den ändrar till innan den blinkar för att sedan ändra tillbaka till vad den hade. Detta för att det ska bli lättare för Wictor att använda. La även till en funktion som tar ut en specifik lampa istället för alla lampor. |10:15-15:15(5h)|
||19/2|Presentationer för elaboration|8:30-11:00(2h 30m)|
||19/2|Dokumentationen uppdaterad tillsammans med gruppen|11:00-12:00(1h)|
||19/2|Peer review|14:30-15:30(1h)|
||19/2|Har med Mathias och Lucas uppdaterad äldre dokumentation som inte stämmer.|15:30-16:00(30m)|
|||Summa|21h 45m|
|||Tid totalt i projektet|78h|

***
#Iteration 5 (16h 30m) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||22/2|handledarmöte|9:15-9:30(15m)|
||22/2|Kan nu testa så att funktionen(setWarning) jag gjorde om förra veckan fungerar. Det gör den|9:30-10:00(30m)|
||22/2|Hjälpte Lucas med requests mot sitt api. La till req.end LightHandler|10:00-11:00(1h)|
||22/2|Kollat på olika testramverk och vilka som folk tycker är bäst. Verkar som att mocha lät lätt och bra.|11:00-11:30(30m)|
||22/2|Kollat mer på mocha: testat använda det med exempelapplikationer och implementerade det på colorTimeConverter istället för den nuvarande testkoden.|12:30-16:00(3h 30m)|
||23/2|Mer tester i mocha. Har lite problem i hur man använder det i funktioner som returnerar promise.|10:15-12:00(1h 45m)|
||23/2|Fick ett mocha test att fungera mot promise funktion.|12:30-13:15(45m)|
||23/2|Hjälpte Mathias med en bugg... visade sig att det inte var en bugg. Gjorde en liten testapplikation som han kan använda mot apit för att testa istället. |13:15-14:15(1h)|
||23/2|test mot changeColorWithHue med mocha. Fick ut något konstigt felmeddelande när testet failar. Hade missat ett return som man tydligen skulle ha om det misslyckades.(return done() istället för done() som när testet lyckas)|14:30-16:45(2h 15m)|
||25/2|Mer tester i lightHandler. Testet mot changeSaturation buggar av någon anledning och visar ofta fel resultat. Försökt fixa men får den inte att fungera bra, kommenterade därför ut den så länge.|14:00-16:30(2h 30m)|
||26/2|Försökt att få testerna att sluta fungera. Därför kollat igenom de olika testkoderna och funktionerna för att försöka lista ut varför vissa tester buggar. Gjorde en console.log och då verkade allt fungera bättre av någon anledning som jag inte vet... testerna kraschar nu betydligt mindre men det händer fortfarande lite då och då. Antagligen pga att de api anrop man gör mot hue tar lite tid. Det fungerar i alla fall betydligt bättre nu.|13:00-15:30(2h 30m)|
||28/2|Gjort om layouten på testernas dokumentation. Tog lite längre tid pga att proppen gick i huset två gånger så att jag fick börja om...|13:00-14:00, 15:45-16:30(1h 30m)|
|||Summa|18h|
|||Tid totalt i projektet|96h|

***
#Iteration 6 (24h) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||29/2|handledarmöte|9:15-9:30(15m)|
||29/2|La till promises i lightHandler och refakturerade sedan testerna enligt ändringarna. Testerna fungerar nu betydligt bättre|10:15-13:30(3h 15m)|
||1/3|Visat delar i applikationen för Johan, Fixat buggar i socket för ifttt klienten med Mathias.|10:00-11:30(1h 30m)|
||1/3|Rensat upp oanvänd kod och kommentarer i lightHandler. Även skrivit in tiderna på förra veckans iteration och även lite vad som ska göras i denna|12:30-14:30(2h)|
||1/3|Hjälpt Lucas med mocha och Wictor lite med slackreader|14:30-15:30(1h)|
||1/3|Ingen ny kod men har omformaterat koden i lightHandler för att den ska vara mer lättläst|16:15-17:45(1h 30m)|
||2/3|Kollat igenom vad som behöver göras. Har därför läst igenom Mathias kod som jag ska ta över medan han är bortrest. Detta för att lättare kunna sätta mig in i det senare. Även hjälpt Lucas med lite småsaker i mocha-testerna|13:00-14:30(1h 30m)|
||2/3|Readme för lightHandler. Försökt göra den så tydlig som möjligt.|14:30-17:00|
|2|3/3|Testapplikationen i ifttt klienten hade slutat fungera. Visade sig vara en ändring i server.js av Lucas. Lagt till css för när någon är i växjö. Utökat testapplikationen för även kunna ändra deras position till Växjö. Tog bort node_modules ur repot som var uppe på github av någon anledning. Fixade package.json som hade ett namn med mellanslag vilket gjorde att npm install inte fungerade. "name" i package är nu "IFTTT_rest_API" istället för "IFTTT rest API". Fixad diverse kod-konflikter som hade uppstått mellan Lucas och Mathias kod.|12:00-16:30(4h30m)|
||3/3|Slackreader med Wictor. Problem med att skicka meddelanden. Vi måste använda oss av utf-8 encoding. Testat kommandon i chatten|16:30-17:00(30m)|
|2|3/3|Lucas skapade en test funktion åt mig så jag kan testa att ändra rum på en lärare när jag implementerat det. Har nu implementerat det också.|11:00-13:30(2h 30m)|
|2|3/3|CSS för att få allt att passa på sidan. Skalar just nu bara på bredd. Behöver även skala det på höjd. Kommer nog behöva skriva i javascriptet en liten kod som ändrar höjd, bredd antal rader och kolumner beroende på antal bilder. Fungerar just nu okej i porträttvy. Den behöver även fungera bra i landskapsvy|13:30-16:30(3h)|
|||Summa|24h|
|||Tid totalt i projektet|120h|

***
#Iteration 7 (15h 45m) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||7/3|Handledarmöte|9:15-9:45(30m)|
|2|7/3|Försökt tillsammans med Mathias att få lärarkorten att skala korrekt även på höjdled. Det går inte bra. Vi har även testat ett ramverk för det men det fungerade inte heller. Snackat med Wictor som ska testa med gss/ccss senare.|10:30-15:45(5h 15m)|
||8/3|kundmöte|9:15-9:45(30m)|
||8/3|Uppdaterat iteration och tider|10:00-10:30(30m)|
|2|8/3|Fortsatt försök med css|10:30-12:00(1h 30m)|
|2|8/3|Var och pratade med Johan angående skärmen. Storlek, upplösning och bildformat har klargjorts så vi har något att gå efter. Vi fokuserar därför på att få det fungera först och främst på det format dem tänker använda det i. 24 lärare på en på en stående skärm med upplösningen 1920x1080. Vår sida fungerar nu bra mot det.|13:00-15:45(2h45m)|
||10/3|påbörjat presentationsslides|12:30-14:30(2h)|
||11/3|Kommentarer i koden. Påbörjat namnbyte av klassnamn på klientsidan. Ska lägga in lite gss från Wictors kod. Kört alla mina tester och la även till ett extra test för getHueLampById|12:00-14:45(2h 45m)|
|||Summa|15h 45m|
|||Tid totalt i projektet|135h 45m|

***
#Iteration 8 (26h) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||14/3|Handledarmöte|9:15-9:45(30m)|
||14/3|Uppdatering på kravspec. Slides inför presentation. Uppdaterat visionen. Peer review. Finslipning på css i ifttt klienten.|9:45:00-15:45(6h)|
||15/3|Kundmöte|9:15-9:45(30m)|
||15/3|Visat Johan ifttt klienten. Fixat småbuggar i klienten med socket. en .toLowerCase i app.js och det inte ska vara case sensitive i usersettings. Unikt id i usersettings som används för schemasökning och på divarna på sidan istället för namnet då namn orsakade problem om flera hette samma sak. Även startat på slutrapporten|10:00-16:00(6h)|
||16/3|Uppdaterat med gruppen massvis med dokumentation efter svar av Tobias.|10:00-15:00(5h)|
||16/3|Övat på presentationen|15:00-16:30(1h 30m)|
||17/3|Handledarmöte|9:00-11:45(2h 45m)|
||17/3|dokumentation fortsättning|12:00-15:45(3h 45m)|
|||Summa|26h|
|||Tid totalt i projektet|161h 45m|

***
#Avslut (7h 15m) 
|Baskrav|Datum|Beskrivning|Tid|
|----|-------|------|----------:|
||21/3|Fortsättning på slutrapporten|11:00-13:00(3h)|
||22/3|Ytterligare fortsättning på slutrapporten. Borde vara klar nu|12:00-15:30(3h 30m)|
||25/3|Snabbt läst igenom all dokumentation och fixat diverse felstavningar och särskrivningar|13:15-14:00(45m)|
|||Summa|7h 15m|
|||Tid totalt i projektet|169h|