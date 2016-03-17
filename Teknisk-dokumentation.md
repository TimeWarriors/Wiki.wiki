## <u>**API:er**</u>

För att kunna genomföra & ta del utav vårt arbete så måste man använda sig utav följande API:er:

#### <strike>LiveCoding</strike>

#### Slack

Vi använder oss utav Slacks API för att kunna läsa av & hämta ut meddelande ifrån en ett specifikt chatrum som representerar en kurs. Varje gång det pågår en föreläsning så har elever en möjlighet att skriva en fråga eller ett varningsmeddelande till läraren i det specifika chatrummet för kursen. Med hjälp utav vår applikation som vi har byggt så visas meddelandet som eleven har skrivit på en skärm som läraren kan läsa av utan att behöva stå vid en dator.


#### Philips HUE

Huvuduppgiften med vårt arbete är att visualisera med hjälp utav lampor en status på en specifik sal. Om den är ledig, om det börjar närma sig en bokning på schemat för salen eller om salen är upptagen. Varje sal har en egen lampa med ett eget ID som representerar just den specifika salen som den sitter inkopplad i.
 
Lamporna som är inkopplade är av typen Philips HUE, med en teknik som gör det möjligt att ändra färg, brightness eller om den ska lysa konstant eller om den ska blinka. För att ta del & ändra de möjligheterna så måste man använda sig utav Philips HUE:s API. I vår modul som vi har byggt kring lamporna har vi använt oss utav Philips HUE:s API för att hämta ut en specifik lampa & ändra de möjligheter som tidigare har nämnst med hjälp av att ange ett unikt ID som representerar en specifik sal.


#### IFTTT
Vi använder oss utav ett API som vi bygget emot IFTTT för att göra en närvaroklient i vårt projekt. Lärarna som har IFTTT installerat på sina mobiler ändrar i sina inställningar inom vilken radie de tycker att de ska visas som tillängliga i skolan/på jobb. Vi behandlar API:et i den skala att vi ber om en request ifrån varje lärare. När deras inställningar slår om att de är inom sin inställda radie så skickas en POST ifrån deras mobiler till vår server som i sin tur uppdaterar DOM:en påklienten bereonde på vilken data som har skickats.


#### Socket.io
Socket.io är ett ramverk för att uppdatera DOM:en på en hemsida eller applikation utav att användaren ska behöva uppdatera sidan manuellt. Ett bra exempel är en chatapplikation. Men i vårt fall så passar Socket.io perfekt ihop med vår modul som vi har byggt för vår närvaroklient. Så när en PUT skickas ifrån IFTTT så uppdaterars närvaroklientens DOM automatiskt med hjälp utav Socker.io


## <u>Driftsättning</u>
Kunden har själv tagit på sig ansvaret att driftsätta projektet. Men vi har meddelat kunden att projektet måste driftsättas på en server som driver Node.Js


## <u>Versionshantering</u>
För versionshantering har vi valt att använda oss utav Git på grund av våra tidigare erfarenheter.
Vi har även valt Github som plattform där vi lägger upp all vår kod då vi känner oss bekväma med plattformen samt att den är världsledande inom sin bransch.


## <u>Dokumentation</u>
På grund av att vi redan använder oss utav Github & har all vår kod samlad där så tyckte vi att det var bra att utnyttja deras Wiki-tjänst. Här skriver vi all vår dokumentation för projektet. Det finns undantag då vi använder oss utav Google Docs. Dokumenten ifrån Google Docs länkas in på vår Wikisida.


## <u>Kodspråk</u>
För att fullborda vårt projekt, utveckla det så smidigt som möjligt så har vi använt oss utav följande kodspråk:
* HTML5
* CSS3
* JavaScript
* Node.Js
* Vue.Js


## <u>Testning</u>
Då projektet riktar sig mest mot DOM:en så testar vi våra funktioner & vår kod manuellt. Vi har även valt att testa vår backend kod med hjälp av testramverket Mocha. Även en del frontend kod testas med Mocha. 
Denna testkod skrivs manuellt. 

## <u>Arkitektur</u>
[UML diagrams](https://github.com/TimeWarriors/Wiki/wiki/UML-diagrams)


## <u>Modul-hantering</u>
Projektet är uppdelet i fyra stycken delar & varje del representerar vars en modul.
Vi har valt att dela upp projektet i moduler för att alla delar inte ska vara beroende utav varandra & om en kund enbart är intresserad utav en del ska den inte behöva köpa hela paketet(alla moduler).
TimeLamp modulen kräver att man också har TimeEdit modulen.

#### Installation utav moduler
[TimeLamp](https://github.com/TimeWarriors/TimeLamp/blob/master/README.md)

[SlackReader](https://github.com/TimeWarriors/TimeLamp/blob/master/SlackReader/README.md)

[IFTTT_RestAPI](https://github.com/TimeWarriors/IFTTT_RestApi/blob/master/README.md)

[LightHandler](https://github.com/TimeWarriors/TimeLamp/blob/master/lightHandler/readme.md)

[TimeEdit](https://www.npmjs.com/package/timeeditapi)


I rooten för varje modul måste man skriva "npm install" i en konsoll som har stöd för Git. Detta för att installera alla Node moduler som ingår i ramverket Node.Js & alla dess dependency.


## <u>Hur man lägger till en ny lampa i systemet</u>
1. Skruva in lampan i armaturen.
2. Synkronisera lampan med bridgen.
3. Följ den officiella dokumentationen på Philips Hues [sida](http://www.developers.meethue.com/documentation/getting-started)
4. Ta reda på lampans nya id genom ovanstående guide, genom philips hue appen eller genom att använda dig utav funktionen "getHueLamps" i lightHandler.
5. Följ denna [readme](https://github.com/TimeWarriors/TimeLamp/blob/master/settings/README.md) om hur man går till väga för att synkronisera lampan med ett rum. 


## <u>Hur man lägger till en ny lärare i systemet</u>

1. I roten av IFTTT repot ska man skapa en json fil som heter usersettings.json
2. I denna fil så ska man följa en viss standard för att kunna ha önskad funktionalitet, denna standard är:
`
[
  {
      "userId": "1234",
      "public_data": {
          "name": "Johan_Leitet",
          "presence": false,
          "city": "",
          "inRoom": "",
          "img": "URL_to_profile_picture",
          "publicid": "<uniqueid>"
      }
  }, ...
]
`
3. userId skapas av admin för systemet då detta kan vara i princip vad som helst, detta kommer användas som en nyckel vid anrop till API:et så att inte vem som helst kan ändra data. I tur så blir det också väldigt enkelt om id's väl läcker ut så kan man byta ut det i filen snabbt. presence är bool värdet som är true då en lärare är i ett skol område, annars false. city och inRoom kan initieras som tomma värden, img ska vara en länk till profil bilden för personen. publicid är lite speciel då detta ska vara ID:et som finns på varje person på deras TimeEdit schema.

Exempel: Johan Leitets schema URL är: https://se.timeedit.net/web/lnu/db1/schema1/s.html?i=6Y7XYQQ7wZ36QvZ5071875y6YQ8

Då blir hans id på timeedit stycket efter "...html?i=" vilket då gör 6Y7XYQQ7wZ36QvZ5071875y6YQ8 till hans publicid. Varför detta specificeras som ett publicid och inte timeeditid är för att det också används på clienten för att ge unika id'n till en lärares div-tagg.

När det är ifyllt korrket så är en lärare nu med i systemet och kan koppla IFTTT anrop till servern.

* (Bonus: IFTTT setup): Detta beskrivs i punkt och pricka i README filen i [detta repot.](https://github.com/TimeWarriors/IFTTT_RestApi)


## <u>Hur man lägger till en ny slackkanal i systemet</u>
[README steg-för-steg](https://github.com/TimeWarriors/TimeLamp/tree/master/SlackReader#how-does-slackreader-know-which-channels-to-act-on)

För att lägga till en Slack-kanal för SlackReader krävs det att man specificerar kurskoden för kanalens tillhörande kurs i filen *[courses.json](https://github.com/TimeWarriors/TimeLamp/blob/master/SlackReader/courses.json)*.<br /> 
**Se exempel nedan för förtydligande** 

```
{
  "codes": [
    "1dv409",
    "1dv405",
    "1dv450"
  ]
}
```

**Viktigt!**<br />
Den specificerade kurskoden måste vara inkluderad i namnet på den skapade Slack-kanalen.<br />
**Exempel**: "1dv024-oop", "1dv406-asp_net-wf", "1dv405-databasteknik", "1dv42e-exjobbwpud".<br />
(Kurskoden måste inte inkluderas i början av namnet).