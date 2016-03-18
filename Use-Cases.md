##Philips Hue
###Use case 1
* En person går förbi ett rum och kollar på en lampa för att se om det är ledigt eller ej
 * Lampan fungerar ej och personen kan inte se om rummet är ledigt eller ej -> fail
 * API:t mot schemat får fel information eller så är schemat inte uppdaterat och lampan kan då visa fel status på rummet -> fail
 * Personen lider av färgblindhet och kan ej tolka lampan korrekt. -> Fail

###<strike>Use case 2
* <strike>En lärare håller en föreläsning som ska sändas på nätet och ser via lampan om streamen är ok.
 * Lampan fungerar ej och läraren vet ej om allt är som det ska -> fail
 * Lampan informerar inte korrekt. Läraren förlitar sig för mycket på lampan och tror att allt är som det ska -> fail</strike>

##<strike>Blink(1) mk2
###<strike>Use case 1
* <strike>En elev vill prata med en lärare och kollar därför på tavlan där lamporna lyser beroende på om lärarna är tillgängliga eller ej.
 * Lampan fungerar inte och eleven vet inte om läraren är tillgänglig eller ej -> fail
 * Läraren informerar inte systemet att denne är i/lämnat skolan och lampan visar då fel status -> fail</strike>


##Slack
###Use case 1
 * 1 En lärare håller en föreläsning och ser en kommentar på en skärm i klassrummet.
 * 1.A Det är en kommentar innehållandes "#?" vilket indikerar en fråga som läraren gör sitt bästa att besvara. -> Success.
 * 1.B Det är en kommentar med en "#!" vilket indikerar ett problem med föreläsningens stream, läraren gör sitt bästa för att ta hand om situationen. -> Success.
 * 1.C Läraren är blind och ser inte kommentaren. -> Fail.
 * 1.D Skärmen är trasig och läraren ser inte kommentaren. -> Fail.

###Use case 2
 * En i Slack-chatten "spammar" och är allmänt irriterande.
 * Slack-Bot:en bannar dem under en viss tid och situationen är omhändertagen. -> Success.

##Närvaro klienten
###Use case 1 
 * 1. En elev går till närvaro-skärmen för att se om läraren han/hon söker efter är tillgänglig.
 * 2.A Skärmen är avstängd och eleven får inte datan han/hon söker efter. -> Fail.
 * 2.B Skärmen gör sitt jobb och visar statusen av alla registrerade lärare. -> Success.

##IFTTT API
###Use case 1 
* 1.A En lärare blir registrerad i settings-filen och gör en setup via IFTTT och är registrerad i systemet. -> Success
* 1.B En lärare vill inte bli registrerad i systemet och blir utesluten från settings-filen. -> Fail

##TimeLamp
###Use case 1 
* 1. En elev är ett geni och kommer på en jättebra ny funktion till lampsystemet och får tillstånd att göra sin egna modul till den.
* 2.A Vårt modulsystem fungerar ej och det sker inte korrekt implementation. -> Fail
* 2.B Eleven skapar sin modul och får den implementerad. Johan lägger in den i systemet. -> Sucess