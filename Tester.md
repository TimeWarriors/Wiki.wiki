Allt ska testas i slutet av iterationen.

Om det inte är specificerat i testerna så sker alla tester manuellt.

Om buggar upptäcks dokumenteras de via github issues och planeras in i nästa iterationsplan om de är stora.

* **[LightHandler](./Tester#lighthandler)**
* **[TimeEdit API](./Tester#timeeditapi)**
* **[TimeLamp](./Tester#timelamp)**
* **[Slack Client](./Tester#slack-client)**
* **[Slack Reader](./Tester#slackreader)**
 * [SlackAPI](./Tester#slackapi)
 * [MessageHandler](./Tester#messagehandler)
 * [ChannelHandler](./Tester#channelhandler)
 * [UserHandler](./Tester#userhandler)
 * [WebSocketHandler](./Tester#websockethandler)
* **[CoolerTimeConverter](./Tester#colortimeconverter)**
* **[IFTTT REST API](./Tester#ifttt-rest-api)**

##lightHandler

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. changeBrightness(lampId, brightness)|Fungerar|2016-03-11|JT|
|2. On(lampId, bool)|Fungerar|2016-02-18|JT|
|3. toggleWarning(lampId, bool, blinkrate)|Fungerar|2016-02-09|JT|
|4. setWarning(lampId, blinkrate, seconds, hue)|Fungerar|2016-02-22|JT|
|5. changeColorWithHue(lampId, hue, secondsToChange) |Fungerar|2016-03-11|JT|
|6. changeSaturation(lampId, saturation) |Fungerar|2016-03-11|JT|
|7. getHueLamps() |Fungerar|2016-03-11|JT|
|8. getHueLampById(lampId, saturation) |Fungerar|2016-03-11|JT|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
|1. changeBrightness(lampId, brightness)|skickas en ny brightness(0-255) ska ljusstyrkan ändras|ljusstyrkan ändras. Denna funktion testas även mot en testkod skriven med mocha. Testkodens resultat var lyckat |
|2. On(lampId, bool)|skickas lampId tillsammans med true/false så ska lampan sättas på eller av|lampan sätts på eller stängs av beroende på vad man skickar in. Denna funktion har även testats med en testkod som skriver ut resultatet i konsolen. Testkodens resultat var lyckat|
|3. toggleWarning(lampId, bool, blinkrate(optional))|man sa kunna sätta igång och stänga av en varningsfunktion som gör att lampan pulserar/blinkar|lampan blinkar/pulserar och den går att stänga av med samma funktion|fungerar|2016-02-09|JT|
|4. setWarning(lampId, blinkrate, seconds, hue)|man ska kunna sätta lampan på att pulsera/blinka under x antal sekunder. Den ska blinka i den hue man anger för att sedan byta tillbaka|lampan pulserar så snabbt, länge och i den färg som man specificerat och byter sedan tillbaka till korrekt färg|
|5. changeColorWithHue(lampId, hue, secondsToChange)|Man ska kunna ändra färg på lampan med en hue kod.|Färgen ändras med med korrekt inparametrar. Denna funktion har testats med en testkod skriven i mocha. |
|6. changeSaturation(lampId, saturation)|Man ska kunna ändra färgmättnaden|Färgmättnaden ändras korrekt. Denna funktion testas med testkod skriven med mocha. Testkodens resultat var lyckat|
|7. getHueLamps()|Man ska kunna få ett json objekt med alla lampor installerade på bridgen|Ett json objekt med lamporna returneras. Denna funktion testas med testkod skriven med mocha. Testkodens resultat var lyckat|
|8. getHueLampById()|Man ska kunna få ett json objekt med en specificerad lampa |Ett objekt med json lampan returneras. Denna funktion testas med testkod skriven med mocha. Testkodens resultat var lyckat|

[Till toppen](./Tester#)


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

[Till toppen](./Tester#)


##timeLamp

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|||||

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
||||

[Till toppen](./Tester#)

##Slack client

[Till toppen](./Tester#)

## SlackReader ##

#### SlackAPI ####

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
| 1. constructor(eventEmitter) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 2. startUp() | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 3. updateUsersFile() | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 4. updateChannelsFile() | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 5. initWebSocket() | Fungerar | 2016-03-15 | Wictor Kihlbaum |

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
| 1. constructor(eventEmitter) | Constructorn ska initiera ’UserHandler’, ’ChannelHandler’ och ’WebSocketHandler’. Efter detta ska ’startUp()’ kallas på. | Förväntat resultat sker. |
| 2. startUp() | Startar upp systemet. Först kallas updateChannelsFile() och updateUsersFile(). Avslutningsvis kallas initWebSocket(). Systemet är därmed igång. | Förväntat resultat sker. Varje funktion kallas på i tur och ordning med hjälp av modulen ”async/await”. |
| 3. updateUsersFile() | Funktionen ska i tur och ordning kalla på getAllUsers(), sortOutUserProps() samt saveUsers(). | Förväntat resultat sker. Varje funktion kallas på i tur och ordning med hjälp av modulen ”async/await”. |
| 4. updateChannelsFile() | Funktionen ska i tur och ordning kalla på getAllChannels(), sortOutChannels(), getScheduleForChannels(), getLampIDForChannels() samt saveChannels(). | Förväntat resultat sker. Varje funktion kallas på i tur och ordning med hjälp av modulen ”async/await”. |
| 5. initWebSocket() | Funktionen ska i tur och ordning kalla på getWebSocketURL() och connectToWebSocket(). | Förväntat resultat sker. Varje funktion kallas på i tur och ordning med hjälp av modulen ”async/await”. |

[Till toppen](./Tester#)

#### MessageHandler ####

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
| 1. constructor(eventEmitter) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 2. setupCoolDownCounters() | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 3. initCoolDown(channelID) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 4. handleMessage(message) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 5. isLectureLive(message) | Fungerar | 2016-03-14 | Wictor Kihlbaum |
| 6. convertToMilliseconds(time) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 7. sortValidHashTags(message) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 8. isValidHashTagIncluded(text, validHashTag) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 9. handleValidHashTags(message) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 10. handleStreamProblem(message, self) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 11. handleUserQuestion(message, self) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 12. handleInfoRequest(message, self) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 13. getLampID(message) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 14. getChannelName(channelID) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 15. getUserName(userID) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 16. callLightHandler(lampID, color) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 17. postBotMessageToChannel(channelID, botMessage, userName) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 18. handleError(error) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 19. getPresentTime() | Fungerar | 2016-03-15 | Wictor Kihlbaum |

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
| 1. constructor(eventEmitter) | Constructorn ska spara den medskickade ’eventEmitter’ samt initiera ’LightHandler’-klassen. Avslutningsvis ska setupCoolDownCounters() kallas på för att sätta upp alla nedräknare till lamporna (Philips hue). | Förväntat resultat sker. |
| 2. setupCoolDownCounters() | Skapa ”cooldowns” för samtliga kanaler. | Förväntat resultat sker. |
| 3. initCoolDown(channelID) | Initiera ”cooldown”-effekt för specifik kanal. | Förväntat resultat sker. |
| 4. handleMessage(message) | Ta emot och behandla/filtrera alla skickade Slack-meddelanden. | Förväntat resultat sker. |
| 5. isLectureLive(message) | Returnera true om ett meddelande skickats inom ramen av start- och sluttid för en specifik föreläsning. Annars returnera false. | Förväntat resultat sker. |
| 6. convertToMilliseconds(time) | Konvertera inskickad sträng (’hh:mm’) till millisekunder. Returnera millisekunder. | Förväntat resultat sker. |
| 7. sortValidHashTags(message) | Sortera ut ett meddelandes tillåtna hashtags samt spara dessa som egenskap (array) i meddelande-objektet. | Förväntat resultat sker. |
| 8. isValidHashTagIncluded(text, validHashTag) | Returnera true om en hashtag är inkluderad i ett meddelande på korrekt vis. Returnera false annars. | Förväntat resultat sker. |
| 9. handleValidHashTags(message) | Kalla på korrekt funktion för varje tillåten hashtag som ett meddelande innehåller. | Förväntat resultat sker. |
| 10. handleStreamProblem(message, self) | Kalla på postBotMessageToChannel() med korrekt meddelande. Förutsatt att kanalens ”cooldown”-effekt är 0 ska ’LightHandler’ även kallas på. | Förväntat resultat sker. |
| 11. handleUserQuestion(message, self) | Kalla på postBotMessageToChannel() med korrekt meddelande. Förutsatt att kanalens ”cooldown”-effekt är 0 ska ’LightHandler’ även kallas på. | Förväntat resultat sker. |
| 12. handleInfoRequest(message, self) | Kalla på postBotMessageToChannel() med korrekt meddelande. | Förväntat resultat sker. |
| 13. getLampID(message) | Returnera lamp-id för en specifik kanals tillhörande föreläsningssal. | Förväntat resultat sker. |
| 14. getChannelName(channelID) | Returnera namnet för en specifik kanal med hjälp av dess ID. | Förväntat resultat sker. |
| 15. getUserName(userID) | Returnera användarnamn för en specifik användare med hjälp av dennes ID. | Förväntat resultat sker. |
| 16. callLightHandler(lampID, color) | Kalla på LightHandler. Skicka med lamp-id, blink-hastighet, tidslängds och färg. | Förväntat resultat sker. |
| 17. postBotMessageToChannel(channelID, botMessage, userName) | Posta ett Bot-meddelande till den Slack-chatt i vilken ett meddelande skickats. Korrekt kanal-id, Bot-meddelande samt användarnamn på den person som skrivit något ska skickas med. | Förväntat resultat sker. |
| 18. handleError(error) | Vid händelse av fel. Logga felmeddelandet. | Förväntat resultat sker. |
| 19. getPresentTime() | Returnera nuvarande tid konverterat till millisekunder. | Förväntat resultat sker. |

[Till toppen](./Tester#)

#### ChannelHandler ####

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
| 1. constructor() | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 2. getAllChannels() | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 3. sortOutChannels(allChannels) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 4. getScheduleForChannels(channels) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 5. getLampIDForChannels(channels) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 6. isTimeDefined(schedule) | Fungerar | 2016-03-15 | Wictor Kihlbaum |
| 7. saveChannels(channels) | Fungerar | 2016-03-15 | Wictor Kihlbaum |

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
| 1. constructor() | Contructorn ska initiera TimeEdit API:et. | Förväntat resultat sker. |
| 2. getAllChannels() | Samtliga kanaler från team ”CoursePress” i Slack ska returneras. | Förväntat resultat sker. Ett JSON-objekt innehållandes bl.a. en array med samtliga kanaler skickas tillbaka. |
| 3. sortOutChannels(allChannels) | Sortera ut de kanaler som angetts i filen ’courses.json’. Spara namn, id och kurskod för var och en av dessa kanaler som JSON-objekt. | Förväntat resultat sker. |
| 4. getScheduleForChannels(channels) | Hämta föreläsningslokal, start- och sluttid för föreläsningen samt spara detta för var och en av de tidigare sparade kanalerna. | Förväntat resultat sker. Förutsatt att kanalens tillhörande kurs har en inplanerad föreläsningen under dagen. |
| 5. getLampIDForChannels(channels) | Förutsatt att en kanals JSON-objekt innehåller egenskapen ”lectureRoom” ska lamp-id hämtas och sparas i samma objekt. | Förväntat resultat sker. |
| 6. isTimeDefined(schedule) | Sök igenom schedule-objektet. Returnera true om objektet innehåller den medskickade parametern (egenskapen) ”time”. | Förväntat resultat sker. |
| 7. saveChannels(channels) | Samtliga kanaler ska sparas i filen ’channels.json’. | Förväntat resultat sker. Samtliga kanaler med tillhörande egenskaper sparas som JSON-objekt i en array i filen ’users.json’. |

[Till toppen](./Tester#)

#### UserHandler ####

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
| 1. cunstructor() | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 2. getAllUsers() | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 3. getDesiredUserProps(users) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 4. saveUsers(users) | Fungerar | 2016-03-13 | Wictor Kihlbaum |

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
| 1. cunstructor() | Inget test krävs. Constructor är tom. | X |
| 2. getAllUsers() | Samtliga medlemmar från team ”CoursePress” i Slack ska returneras. | Förväntat resultat sker. Ett JSON-objekt innehållandes bl.a. en array med samtliga användare skickas tillbaka. |
| 3. sortOutUserProps(users) | Ett JSON-objekt ska returneras med enbart samtliga användares namn och id. | Förväntat resultat sker. |
| 4. saveUsers(users) | Samtliga användare ska sparas i filen ’users.json’. | Förväntat resultat sker. Samtliga användares namn och ID:n sparas som JSON-objekt i en array i filen ’users.json’. |

[Till toppen](./Tester#)

#### WebSocketHandler ####

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
| 1. constructor(eventEmitter) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 2. getWebSocketURL() | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 3. connectToWebSocket(url) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 4. handleConnection(connection) | Fungerar | 2016-03-13 | Wictor Kihlbaum |
| 5. handleError(error) | Fungerar | 2016-03-13 | Wictor Kihlbaum |

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-----|----|
| 1. constructor(eventEmitter) | Constructorn ska initiera en ny ’MessageHandler’ och skicka med ’eventEmitter’. | Förväntat resultat sker. |
| 2. getWebSocketURL() | Funktionen ska returnera den URL som krävs för att ansluta till Slacks WebSocket-server. | Förväntat resultat sker. Funktionen returnerar ett JSON-objekt med bland annat en temporär URL för anslutning. |
| 3. connectToWebSocket(url) | Funktionen ska vid lyckad anslutning kalla på ’handleConnection()’. Funktionen ska vid ett eventuellt fel kalla på ’handleError()’. | Förväntat resultat sker. |
| 4. handleConnection(connection) | Vid händelse av att ett meddelande tas emot ska detta skickas vidare till funktionen ’messageHandler()’ i klassen ’MessageHandler’. Vid händelse av ett eventuellt fel ska funktionen kalla på ’handleError()’. | Förväntat resultat sker. |
| 5. handleError(error) | Funktionen ska logga felet. | Förväntat resultat sker. |

[Till toppen](./Tester#)

##colorTimeConverter

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. getColor(startTime, endTime, currentTimePassed, startColor, endColor)|fungerar|2016-02-22|JT|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|Status|Senast Testad|testad av|
|-----|-----|--------|-----------|----------|-------|
|1. getColor(startTime, endTime, currentTimePassed, startColor, endColor)|getColor returnerar ett hue-värde som är samma som om lampan har fadeat i x minuter|Ett mocha-test har skrivit för att kolla så att funktionen returnerar ett förväntat värde. Testet lyckas|fungerar|2016-03-11|JT|

[Till toppen](./Tester#)


##IFTTT REST api

**Översikt**

|Funktion|Status|Senast Testad|testad av|
|-----|-----|----|-------|
|1. Server|---|---|---|
|1.1 app.post('/update/:id/:city/:presence', function(req, res)...|Fungerar|18/3-16|LW|
|1.2 app.get('/', function(req, res)...|Fungerar|18/3-16|LW|
|1.3 app.get("/userData", function(req, res)...|Fungerar|18/3-16|LW|
|2. queueHandler|---|---|---|
|2.1 AddToQueue(user)|Fungerar|18/3-16|LW| 
|2.2 handelQueue(changes)|Fungerar|18/3-16|LW|
|2.3 [private method] UpdatePresence()|Fungerar|18/3-16|LW|
|3. scheduleHandler|---|---|---|
|3.1 getUserSchedule(user)|Fungerar|18/3-16|LW|
|3.2 InitiateTimers()|Fungerar|18/3-16|LW|
|3.3 scheduleEvents(scheduledEvents, fileName)|Fungerar|18/3-16|LW|
|4. Ändra färg på bakgrund på respektive div-tag|Fungerar|2016-03-14|JT|

**Detaljerade resultat**

|Funktion|Förväntat resultat|Verkligt resultat|
|-----|-------|--------|
|1.1|(Enhetstest) Vid inskickning av korrekta parametrar så ska användaren läggas till i en kö|När ett korrekt id skickas in så läggs användaren in i kön.|
|1.1|(Enhetstest) Vid inskickning av felaktiga parametrar så ska användaren inte läggas till i kön.|När ett felaktigt id skickas in så läggs användaren inte till i kön.|
|1.2|(Enhetstest) Vid en get av sidan så ska statusenkoden vara 200|När en get körs av klienten så är statuskoden 200|
|1.3|(Enhetstest) Vid en get av denna URL:en så ska en array skickas tillbaka som innehåller objeckt|Då man hämtar den publika datan så är den i array format.|
|2.1|(Enhetstest) Vid inskickning av 2 användare vid exakt samma tidspunkt så ska båda läggas till i kön.|Då ett timat event lägger till 2 användare vid samma tid fast i 2 olika anrop så las båda till i kön.|
|2.2|(Enhetstest) Vid inskickning av data där addedCount är större eller lika med 1 och updateTimer är undefined så ska en timer initieras|Då addedCount var större eller lika med 1 och updateTimer är undefined så initerades en timer.|
|2.2|(Enhetstest) Vid inskickning av data där addedCount är större eller lika med 1 och updateTimer är definerat så ska en timer inte initieras|Då addedCount var större eller lika med 1 och updateTimer är definerat så initierades inte en timer.|
|2.2|(Enhetstest) Vid inskickning av data där addedCount är lägre eller lika med 0 och updateTimer är undefined så ska en timer inte initieras|Då addedCount var lägre eller lika med 0 och updateTimer är undefined så initierades inte en timer.|
|2.2|(Enhetstest) Vid inskickning av data där addedCount är lägre eller lika med 0 och updaterTImer är definerat så ska en timer inte initieras|Då addedCount vad lägre eller lika med 0 och updateTimer är defined så initierades inte en timer.|
|2.3|(Manuellt test) När en timar har initieratsSå ska denna metod kallas på som ska skriva om presence statusar på användarna som är i kön.|När kö timern har gått ut så körs denna metod lyckat och uppdaterar statusen på alla användarna i kön.|
|3.1|(Manuellt test) Då namnet på en användare inte hittas så ska ett fel loggas.|Vid körning av metoden då användarens namn inte hittas så fångas felet och loggas.|
|3.1|(Manuellt test) Då namnet på en användare hittas så ska ett array värde läggas till på user objektet som innehåller alla deras bokningar för dagen.|När timeEdit API:et lyckas hitta användarens namn så läggs en array till på user objektet som innehåller all boknings data för dagen, därefter retuneras hela objektet.|
|3.2|(Manuellt test) Utav användning av metod 3.1 så ska den dagligen vid en bestämd tid skapa en array i följande format: [{time: 12:00, events: [{id: userID, room: scheduledRoomToBeIn}, ...]}, ...] som skickas till metod 3.3|Vid den bestämda reaccurance reglen så skickar metoden lyckat en rätt strukturerad array till medtod 3.3|
|3.3|(Manuellt test) Utan användning av data från medtod 3.2 så ska events skapas som körs vid den givna tiden och ändrar statusen på alla användare som är registrerarde på det eventet. TIPS: Att hård koda in tiden kan vara buggigt då den senaste bindade datan för eventet används.|Vid den givna tiden så skrev den över korrekt data för korrekta användare.|
|4. Ändra färg på bakgrund på respektive div-tag|Att en specifik div-tag ska visa grönt om den är true & röd om den är false. Gul om den är true och platsen inte är Kalmar |Stämmer överens med förväntningarna|

[Till toppen](./Tester#)