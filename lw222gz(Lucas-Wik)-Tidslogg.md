**Då jag var väldigt slarvig i början av projektet med min tidslogg så kan tydliga förbättringar börja ses vid början av Iteration 3.**


|Vecka|Arbete|Baskrav/ Arbetsområde|Spenderad tid|
|----|------|-------|----------:|
|Vecka 3(Iteraton 0)|19/1 - Introduktion och gruppmöte med de de flesta i vår grupp **upp** och gick igenom roller, bokade möte med kunden, tänkte över olika tider för handledare möten. |---|2h(9:15 - 11:15)|
||20/1 - Var på kundemöte och vi som grupp har börjat diskutera arkitekturen av arbetet och hur vi ska dela upp det. Gjort slack grupper och all kommunikation ska vara up and running just nu, det enda kvar är egentligen att skapa vårt delat drive dokument men det tar vi imorgon. Kollade också på lite demo videos om node.js|---|3h 30min(8:15-11, 12-12:45)|
||21/1 - Tyvärr har jag blivit förkyld idag då gruppen hade ett möte där projekt planen skrevs, riskhantering osv. Jag har följt och läst dokumentationen de skrev dock genom drive men kommunikationen har varit ett problem. Jag skrev också den första iterations planen samt läste igenom en tidigare slutrapport. |---|2h(13:00 - 15:00)|
|||Summa|7½h|
|…|…|…|…|	
|Vecka 4(Iteration 1)|25/1 - Vart på handledar möte samt så har vi skrivit vision, updaterat risklistan samt gåttigenom saker vi  som grupp och richard har visat upp en liten prototyp some han skrivit. Den ser väldigt stabil ut att gå ut ifrån.|---|2h 45min(9.15 - 12:00)|
||26/1 - Pluggade lite node.|Forskning|1h (16:00-17:00)|
||27/1 - Började skriva lite på kravspecifikation med Anton och Jonas|Dokumentation|½h (11:00-11:30)|
||29/1 - Johan har blivit kry nu så våra kund ansvariga hade ett möte med honom i morse, vi har kunnat på börja lite eftersom vi har fått lite nya uppgifter. En av dem är att vi ska kunna göra så att HUE lamporna ska kunna blinka rött när det är problem med livestreamen, för detta kommer vi behöva använda adobe connecet API:et så har spenderat hela dagen att läsa om det samt att försöka hitta något vi skulle kunna använda att läsa av streamens status. Inte hittat något väldigt användabart ännu men jag har skickat ett mail till deras kund service för utveckling och hoppas att de kan tipsa om något smidigt sätt att kunna komma åt streamens status.|---|3h(12:05-15:05)|
||30/1 - Satte igång min arbetsmiljö samt så har det varit fortsatt forskning om adobe connect men inte mycket nytt har man lyckats komma fram till, vi har några frågor som kommer tas upp på kundmötet där vi förhoppnignsvis kan få reda på vad sco-id är och om vi har tillgång till det.|Forskning|3h(12:00 - 15:00)|
|||Summa|10h 15min|
|…|…|…|…|
|Vecka 5(Iteration 2)|1/2 - Vart på handledar möte, strukturerat om våran kravspecifikation samt lagt till riskerna de är bundna till. Har fortsatt att kolla runt lite om adobe connect men tar och väntar med det mer till imorgon efter kundmötet. Har också strukturerat om våran iterations plan så att den är mer specifik om vad vi ska göra samt i tur så kan man se riskerna de är länkade till.|---|4h (9:15-13:15)|
||2/2 - Mötte upp gruppen klockan 10:00 idag då vi började med att gå igenom kundmötet lite snabbt, därefter så lästa jag och Wiktor igenom mer om adobe connect och försöka få en bra idé om hur vi skulle ta och kommunicera med skärmdelningen. Efter ha läst igenom några sista sidor vi misstänkte kunde ge gjälp så har vi satt det åt sidan eftersom vi lärde oss idag på kundmötet att LNU använder typ 5 såna här streaming tjänster, så istället så tänkte vi skriva liknande funktionalitet fast emot livecoding.tv som är den näst mest använda. Dock så är deras API i closed beta så vi var tvunga att söka om tillstånd, har fått svar men vi har inte fått vår API nyckel ännu men det ser bra ut. Efter jag skickade det mailet så började jag jobba emot slack's API för att försöka kunna läsa statusen av en bot chat som Johan har som styrs av IFTTT, dock så blev jag blockade när jag väl lyckades göra en authenticate. Har kontaktat Johan och ser om han kan hjälpa eftersom jag tror att han är admin för slack gruppen. Möjligt annan lösning är att man gör en egen slack grupp och bjuder in alla lärare's bot konton till den.|---|6h (10:00 - 16:00)|
||3/2 - Fick kommunikationen med slack API:et att fungera men vi upptäckte idag att man kan koppla IFTTT direkt till en blink(1) lampa, så vi väntar in vad Johan tycker om vi ska använda slack, skriva ett rest API för ett IFTTT event eller att lärarna kopplar sig direkt upp emot en blink(1) lampa och att vi inte behöver göra någon funktionalitet för det.|---|5h (11:15-16:15)|
||4/2 - skrev presentationen och planerade den inför imorgon.|Dokumentation|1h(11:15-12:15)|
||5/2 - var och hade inception presentationen och kollade på några andra gruppers presentationer.|---|1h 15min (8:30 - 9:45)|
||5/2 - Skrev peer review med alla förrutom Anton eftersom han var tvungen att dra hem. Skickade också in den efter att vi var klara.|Dokumetation|3h 30min (10:00-13:30)|
|||Summa: |20h 45min|
|…|…|…|…|
|Vecka 6(Iteration 3)|8/2 - Handledarmöte|---|15min(9:15-9:30)|
||8/2  Började med att förstå hur IFTTT anropen fungerar och hur de görs, därefter börjad jag skriva själva API:er. Hade lite problem i början med att få API:et att köras lokalt men sen gick det snabbt. Jobbade med krav 1 och 2.  Båda är "klara" men har inte testats ännu eftersom vi inte vet hur Johan vill hosta API:et, det slutliga kommer att göras imorgon då jag också hoppas på att kunna testa det. Skrev också en guide för hur man gör när man ska connecta ett IFTTT event till API:et och vad som behövs skickas med.|Baskrav 2|4h (9:30-13:30)|
||9/2 - Diskussioner om uppbyggnad, vi gick igenom kundmöte, haft diskussioner med Johan som grupp och planer har ändrats ganska drastiskt, det visar sig att vi ska skita i Adobe Connect och blink lampan i papperskorgen. |---|1h 5min(11:20 - 11:40, 15:15-16:00)|
||9/2 - Började skriva test kod för restAPI:et, hittade en bugg då för någon anledning så är min req.body ett tomt obj. Har verkligen problem med detta just nu då jag fortfarande inte listat ut varför och det börjar gå mig på nerverna.|Baskrav 2|2h 55min(11:40-12:40, 13:10-15:15)|
||11/2 - Fortsatte att jobba med buggen jag hade då req.body var tom. Gav upp på att köra med en json body och kör ist parametrar i url'en. Kan nu testa API:et med ett test script.|Baskrav 2|2h 20min (11:10-12:40, 13:10-14:00)|
||11/2 - Började fundera över hur man skulle kunna bygga upp en bra prototyp och skrev några enkla kommandon som jag testade och testade att göra lite olika ajax anrop. Jonas hjälpte till att skapa strukturne.|Baskrav 2|2h 15min (14:00-16:15)|
||12/2 - Vi möttes upp för att snabbt gå igenom vad vi har gjort denna veckan och hur vi ligger till med de uppdaterade kraven.|Möte med gruppen|45min(11:40-12:25)|
||12/2 - Jag och anton bröt ut userData från settings filen och gjorde en ny settings fil som rest apiet nu är skrivet emot, samt så sparar vi värden som presence eftersom vi ska göra en klient ist för att anvädna blink lampan.|Baskrav 2|55min(12:25-13:20)|
||12/2 - Richard tipsade om att använda web sockets till api:et, jag hade ingen aningin om vad det redigt var för något. Kollade upp en guide och implementerade det så att nu kan vi uppdatera div:arna i real tid via socket.js scriptet i klienten.|Baskrav 2|2h 5min(14:00-16:05)|
||14/2 - Jag och Jonas satt å uppdaterade dokumentationen om kraven, tester och påbörjade nästa veckas iterations plan som vi färdigställer imorgon.|Dokumentation|1h(19:00-20:00)|
|||Summa: |17h 35min|
|…|…|…|…|
|Vecka 7(Iteration 4)|15/2 - handledar möte|---|30min(9:15-9:45)|
||15/2 - Uppdaterade iterationsplan, test dokumentation mm.|Dokumentation|1h(9:45-10:45)|
||15/2 - Uppdaterade mitt test script så att det inte är i behov utav manuell testning, det enda som behövs är att scriptet körs.|Testning|2h 15min(10:45-13:00)|
||15/2 - Började fundera över hur man ska göra den här busy saken och tror att göra det till sin egna modul lär bli enklast, har kollat runt lite på richards kod, gjort en branch och ett script jag knappt börjat skriva i.|Baskrav 2|1h 15min(13:00-14:15)| 
||16/2 - Gick igenom kund mötet och uppdaterade dokumentationen med gruppen.|Dokumentation/ extra möte|1h (10:00-11:00)|
||16/2 - Har börjat skriva scriptet för att sätta en användares status till busy, använder Richards TimeEdit modul för att kunna läsa av ifrån TimeEdit. Har också skaffat kunskap om hur det funkar med node-schedule för att kunna göra events som sker vid en viss tid (läsa in schemat dagligen för att skapa events.). Och efter disskusion i morse så kom vi till slutsatsen att vi inte behövde ha API:et och klienten i samma repo som TimeLamp eftersom de inte längre har en connection när blink lampan togs bort så vi delade upp det i ett nytt repo. Vi kommer nu att arbeta i det repot istället.|Baskrav 2|5h(12:25-17:25)|
||18/2 - Jag å gruppen satt och förberedde vår presentation inför imorgon, gick också igenom lite av dokumentationen yttligare en gång eftersom vi fick en ny krav uppdatering igår.|Dokumentation|2h (10:00-12:00)|
||18/2 - Fortssatte jobba med busy status är nästan klar, har ett problem dock, den skriver ju nu över för bara en användare när 2 stycken events händer EXAKT samtidigt, tror jag vet varför då den skriver över den första uppdateringen med den andra uppdaterningen|Baskrav 2|4h (12:00-16:00)|
||19/2 - Var på Elaboration presentation.|Forskning|2h 30min(8:30 - 11:00)|
||19/2 - Uppdaterade vår dokumenatation yttligare en bit (gjorde också ett snabbt test på mitt API, det misslyckades tyvärr.)|Dokumentation|1h (11:00-12:00)|
||19/2 - Jag, Jonas, Richard och Mathias skrev snabbt ihop en peer review till grupp 0|Dokumentation|50min(14:40-15:30)|
|||Summa: |21h 20min|
|…|…|…|…|
|Vecka 8(Iteration 5)|22/2 - Handledare möte|Handledare möte|20min(9:15-9:35)|
||22/2 - Uppdaterade iteration 4 med spenderad tider och skrev Iteration 5 med gruppen.|Dokumentation|45min(9:35-10:20)|
||22/2 - Gjorde refakturering för hur statusar hanteras eftersom jag kom på att om det sker 2 eller fler calls exakt samtidigt förra veckan så skrivs bara en av dem in.|Baskrav 2|6h(10:20-16:20)|
||23/2 - Är svagt förkyld så har inte kunnat göra allt för mycket idag men har refakturerat scheduleHandler så att den nu istället ska lägga upp ett event för varje tid som ett event händer på, alltså att alla som börjar eller slutar ett schemalagt event vid te x 15:15 får alla sina statusar ändrarde i ett och samma anrop istället för att alla har varsitt. Måste dock testas imorgon, inget har gjorts i själva API:et än heller för att kunna ta emot detta anropet.|Baskrav 2|3h 30min(13:00-16:30)|
||24/2 - Fortfarande lite sjuk så var ingen produktiv idag heller men testade lite av gårdagens implementation och fixade så att settings filen skrivs över så all data sparas korrekt. Måste nu bara skriva test kod för det jag har refakturerat denna veckan samt är det lite små saker här och där (consol.logs, vad de som jobbar på klienten vill ha med skickat i io.emit etc...) men tänkte ta det nästa gång vi alla är i skolan och jag är frisk.|Baskrav 2|1h(10:00-11:00)|
||25/2 - Fixade snabbt så att socket emitsen skickar med behövd data för klienten.|Baskrav 2|50min(10:40 - 11:30)|
||25/2 - Gjorde en välbehövlig omstrukturering av min tidslogg.|Dokumentation|30min (11:30-12:00)|
|||Summa|12h 55min|
|…|…|…|…|
|Vecka 9 (Iteration 6)|29/2 - Handledar möte|Handledar möte|15min (9:15-9:30)|
||29/2 - Gjorde välbehövd refaktorering, tog hand om säkerhets risker och gjorde koden allmänt lättare.|Baskrav 2|2h 30min(9:30-12:00)|
||29/2 - Började testa att skriva lite mocha testning, funkar ok men har fortfarande ett problem då min server ger socket hang up error. Måste ta reda på varför detta sker imorgon.|Testning|2h (12:00-14:00)|
||1/3 - Jag var med på kundmötet då jag var lite nyfiken och ville få samma vision som kunden för IFTTT API:et då jag kände att jag började drifta av lite i ett annant håll.|Kundmöte|15min (9:15-9:30)|
||1/3 - Då jag listade ut att gårdagens bugg var att jag inte hade någon res.send (Tydligen var det ett måste) så fortsatte jag med refaktorering då jag ändrade scopes (bytte ut alla var mot let mm.) då detta också introducerade några buggar då vissa värden blev undefined och behövdes fixas.|Baskrav 2|2h 30min(9:30-12:00)|
||1/3 - La snabbt till så man nu också kan skicka in en stad i update callsen, tog samt bort busy statusen eftersom den inte behövs.|Baskrav 2|1h(12:00-13:00)|
||1/3 - Fortsatte att skriva lite enhets tester och lära mig hur mocha fungerar. Känner att detta är MYCKET mer effektivt än att sitta och skriva ett test script som jag gjorde innan för att testa. Har också manuellt testat för dagens nya refaktorering/ implementation.|Testning|2h 20min(13:00-15:20)|
||1/3 - Uppdaterade test dokumentationen för IFTTT då Jonas gjorde en bättre struktur utav det förra veckan.|Dokumentation|20min(15:20-15:40)|
||2/3 - Skrev mer tester och gjort manuella tester för de metoder jag inte kunde testa.|Testning|3h(12:45-15:45)|
||2/3 - Uppdaterade test dokumentationen med flera tester och mera detaljerat på de manuella testerna som genomfördes igår.|Dokumentation|40min (15:45-16:25)|
||3/3 - Implementerade den dagliga reseten av presence statusen, funderade vart den skulle passa som bästa och det görs samtidigt som när det skapas events för användares schemalagda events.|Baskrav 2|30min (11:30-12:00)|
||3/3 - Gjorde lite finishing touches och funderade över att ha en settings fil där en admin kan skriva in meddelanden som anges då en lärare är i skolan men inte har något på schemat, men lär det vara. Skrev också ett tillfälligt test i som anropas i server.js för att hjälpa testning på klienten när en sal sätts på en användare.|Baskrav 2|
||4/3 - Uppdaterade README filen för IFTTT repot med en installtions och bruk anvisningar. Samt så skrev jag en väldigt detaljerad guide för att koppla upp en användare emot IFTTT. Också uppdaterat testdokumentationen en del.|Dokumentation|1h 10min (15:00-16:10)|
||5/3 - Skrev om testet åt klienten då jag upptäckte det jag skrev igår var helt fel och fungerade ej. Samt var det en snabb hotfix i queueHandler då Jonas kom på att om en lärare lämnar skol området under ett schemalagt event (ex. tidigt avslut, blir sjuk på plats etc.) så har fortfarande läraren en sal under sitt namn då de inte är på skol området. Hotfixen var dock bara att lägga till en rad i queueHandler.|Testning|30min(11:15-11:45)|
||5/3 - Då vi behövde göra ett UML diagram för slack reader tog jag, Wictor och Anton och gick igenom hur det skulle bli uppbygt/ är uppbyggt och gjorde en första version av det. Just nu så är diagrammet brytit ut för sig själv då det egentligen ska vara med i Main System diagrammet men det kommer att sättas ihop vid senare datum. Gjorde också en update på IFTTT API:et's UML diagram. Har också tatt en allmän koll på vår dokumentation då jag har uppdaterat lite use cases, krav mm.|Dokumentation|3h 30min(11:45-15:15)|
|||Summa|23h 30min|
|…|…|…|…|
|Vecka 10 (Iteration 7)|7/3 - Yttligare ett handledarmöte som gick bra. Disskuterade mest hur redo vi är för publish denna veckan.|Handledar möte|25min(9:15-9:40)|
||7/3 - Började med att uppdatera IFTTT's UML diagram genom att rätta lite fel samt att jag gjorde en dokumentation om hur det funkar i sekvens. Varit lite här och där och snabb hjälpt med IFTTT klienten, diskussion om hur vi ska ha kommunikation mellan slackReader och slackReader klienten mm.|Dokumentation/ forskning|2h 20min(9:40-12:00)|
||7/3 - Suttit med Anton och byggt upp grunden för slack reader klienten, då vi har fått restrukturera om på det befintliga och fastnade lite på dumma misstag som berodde på att scriptsen var inlänkade i headern, inte i slutet av bodyn.|Baskrav 3|3h 25min(12:00-15:25)|
||8/3 - Var på kundmöte med hela gruppen.|Kundmöte|30min(9:15-9:45)|
||8/3 - Gick igenom mina tester igen för IFTTT.|Testning|1h(9:45-10:45)|
||8/3 - Varit lite över allt och kollat hur det går för folk i de sista delarna, har också gått igenom varje iterations plan tider då det visade sig att vi hade några iterationer vi glömt att skriva in vissa tider i. Den som låg mest back var på 20 odokumenterade timmar i iterations planen som fanns i någons tidslogg.|Dokumentation|3h(10:45-13:45)|
||10/3 - Började på slut presentationen med gruppen.|Dokumentation|2h(12:30-14:30)|
||11/3 - Skrev om mina kommentarer i min kod då de nya ser mycket bättre ut då de följer en standard. Hade inte någon installerat på mitt Atom så fick hitta en extension som byggde upp snyggare kommentarer. Gick också igenom en del dokumentation då jag uppdaterade risker som inte var stryckna ännu mm.|Dokumentation|2h(12:00-14:00)|
|||Summa|14h 40min|
|…|…|…|…|
|Vecka 11 (Iteration 8)|14/3 - På handledar mötet så hände inte så mycket, det var mest bara en check att vi hade koll på allt osv.|Handledar möte|20min (9:15-9:35)|
||14/3 - Det här är en ganska saftig bit av dokumentation, peer review har gjorts, vi har suttit mycket med vår nuvarande dokumentation dvs. risklista, uml diagram, kravspec, tidsloggar, presentation mm. Gjorde också en release på IFTTT.|Dokumentation|6h 10min(9:35-15:45)|
||15/3 - Då detta var sista kundmötet så var hela gruppen där då vi förväntade oss nyheter om releasen, det var det inte dock. Bara det vanliga kundmöte pratet.|Kundmöte|15min (9:15-9:30)|
||15/3 - Började skriva lite mer i README filen för IFTTT då vi vid klokcan 10 hade ett extra möte. Vi tog upp en bugg som händer om det råkar vara 2 personer på linneuniversitet som har exakt samma namn, då vi kom upp till en lösning för detta så ska vi försöka implementera det denna veckan. Vi har också börjat skriva på slutrapporten.|Dokumentation, extra möte|5h 30min (9:30-12:30), (13:00-15:30)|
||16/3 - Då vi fick feedback from Tobias om vår Inception/ elaboration fas så hade vi en del att fixa så satt och byggde om i vår dokumentation.|Dokumentation|3h 45min(10:00-13:45)|
||16/3 - Då vi kom på en lösning för buggen som uppstår när 2 personer har exakt samma namn så görs nu en sökning på en URL som är unik för varje person på LNU. Denna unika nycklen i URLen kommer att förvaras i settings filen som man senare gör en sökning på.|Baskrav 2|1h(13:45-14:45)|
||16/3 - Vi förberedde och gick igenom hur vi ska presentera vårt projekt imorgon.|Dokumentation/ extra möte|1h 45min(14:45-16:30)|
||16/3 - Fortsatte med refaktureringen utav scheduleHandler för att kunna fixa buggen. I princip så borde det funka men måste ta och testa det.|Baskrav 2|45min(16:30-17:15)|
||17/3 - Var på projekt presentation då jag var med och presenterade samt kollade på alla andras projekt presentationer.|Extra möte|2h 30min(9:00-11:30)|
||17/3 - Efter redovisningen så fortsatte vi med dokumentationen som behövdes göras om, samt så har jag uppdaterat README filen för IFTTT då vi har gjort lite ändringar runt om hur sökningen för schemat sker då nu en extra parameter behövs men en sökning kommer då alltid bara kunna ske på en specifikl lärare och div taggarna's ID på klienten kommer inte kunna ha samma id.|Dokumentation|2h 30min(11:30-14:00)|
||18/3 - Testade refaktorering och där jag efter sen kollade igenom min kod så hittade jag en bugg som skedde när jag förkortade loopen för att göra arrayen med all data för att skapa eventsen. Det var lätt att fixa buggen för jag kunde bara ta bort array splicen som orsakade det, därefter så refaktorerade jag det så att loopen fortfarande är optimerad.|Baskrav 2|3h (10:00-13:00)|
||18/3 - Gick igenom alla tester för IFTTT|Testning|30min (13:00-13:30)|
||18/3 - Uppdaterade kravspecen för IFTTT med den nya standarden vi gjorde.|Dokumentation|30min(13:30-14:00)|
|||Summa|28h 30min|
|...|...|...|...|
|Vecka 12(Slut iteration)|21/3 - Fortsatte med slutrapproten.|Dokumentation|3h (11:00-14:00)|
||21/3 - Fortsatte och färdigställde slutrapporten.|Dokumentation|3h 20min(12:00-15:20)|
|||Summa|6h 20min|
|...|...|...|...|
|||Tid totalt i projektet|163h 20min|
