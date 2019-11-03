### Innehållsförteckning
* [Introduktion](#Introduktion)
* [Hur man använder API](#hur-man-använder-api)
  * [Ett exempel på ett anrop](#ett-exempel-på-ett-anrop)
* [Felhantering](#felhantering)

***


### Introduktion
För att kunna använda dessa webbtjänster, blogg, wiki och kalender, så måste klienten använda sig av API för att kunna göra anropa till funktioner i webbtjänsterna och hämta data i form av JSON. I denna dokumentation så kommer du att får lära dig hur man använder vår API.

### Hur man använder API
För att få tillgång till webbtjänsterna så behövs en API-nyckel. Denna fås när kundens tjänster aktiveras och kan ändras eller återskapas genom att kontakta The Provider. För att göra ett anropa på API så måste det ske genom en POST-metod, men i det följande exempel så sker det genom en GET-metod för att du ska kunna lättare förstå hur vår API är uppbyggd.

### Variabler för början av ett anrop:

| Variabler | Inmatning | Beskrivning |
|-----------|-----|-------------|
| nyckel | varchar | Den unika nyckeln som bevisar att du har tillgång till tjänsten |
| tjanst | blogg/wiki/kalender | Bestämmer vilken tjänst det är som du vill använda dig av |
| typ | function/json | Bestämmer om du vill kalla på en funktion eller visa information med json |
| handling | skapa/redigera/tabort | Bestämmer om du vill skapa, redigera eller ta bort information |
| funktion | Exempel: skapaBlogg | Bestämmer vilken funktion av webbtjänsten du vill använda |

Dessa variabler måste vara med i anropet för att kunna specificera vad det är du vill göra, samt bevisa att du har rättigheter till att göra så. Om du vill veta mer om hur du visar upp en blogg/wiki/kalender med våran JSON var vänligen kolla in [Funktioner för Blogg:JSON](https://github.com/Shrimpis/TP/wiki/Funktioner-för-Blogg:-JSON), [Funktioner för Wiki:JSON](https://github.com/Shrimpis/TP/wiki/Funktioner-för-Wiki:-Json) och [Funktioner för Kalender:JSON](https://github.com/Shrimpis/TP/wiki/Funktioner-för-Kalender:-Json).


#### Ett exempel på ett anrop:

api.php?**nyckel**=v4Pgf9qra2&**tjanst**=blogg&**typ**=function&**handling**=skapa&**funktion**=skapaBlogg&**titel**=

Först så definieras API-nyckel, sedan vilken tjänst, blogg, wiki eller kalender som man vill anropa. Sedan måste typen väljas, alltså om man vill anropa funktionerna eller JSON för blogg. Därefter så måste handlingen väljas mellan skapa, redigera eller ta bort (detta gäller endast för funktioner inte för JSON). Till sist så kommer de variabler 

Nedan finns ett exempel på ett form som skapar en blogg:

```php
1.  <form action="api.php" method="POST">
2.      <input type='hidden' name='nyckel' value='v4Pgf9qra2'/>
3.  	<input type='hidden' name='tjanst' value='blogg'/>
4.	<input type='hidden' name='typ' value='function'/>
5.      <input type='hidden' name='handling' value='skapa'/>
6.      <input type='hidden' name='funktion' value='skapaBlogg'/>
7.  	Bloggens namn<input type="text" name="Titel">
8.  	<input type="submit" value="Skapa Blogg">
9.  </form>

```

### Felmeddelanden
Varje funktion returnerar antingen ett svar eller ett felmeddelande i form av ett JSON-objekt. Nedan finns ett exempel på ett svar. JSON-objektet består av fyra *keys* som har var sitt *value*. Först i svaret finns en statuskod, här är den *202* som står för att funktionen har accepterats korrekt utan problem, sedan *status* som beskriver statuskoden kortfattat, därefter kommer *msg* som beskriver vad funktionen har gjort.

Ett felmeddelande fungerar på samma sätt, den enda skillnaden är att koden inte är 2xx. För mer information om statuskoder se [här](https://github.com/Shrimpis/TP/wiki/Statuskoder).

Ett svar kommer att se ut så här:

**{"code":"202","status":"Accepted","msg":"Kommentaren togs bort."}**
