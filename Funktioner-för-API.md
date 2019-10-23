### Innehållsförteckning
* [Introduktion](#Introduktion)
* [Hur man använder API](#hur-man-använder-api)
  * [Ett exempel på ett anrop](#ett-exempel-på-ett-anrop)

***


### Introduktion
För att kunna använda dessa webbtjänster, blogg, wiki och kalender, så måste klienten använda sig av API för att kunna göra anropa till funktioner i webbtjänsterna och hämta data i form av JSON. I denna dokumentation så kommer du att får lära dig hur man använder vår API.

### Hur man använder API
För att få tillgång till webbtjänsterna så behövs en API-nyckel. Denna fås när kundens tjänster aktiveras och kan ändras eller återskapas genom att kontakta The Provider. För att göra ett anropa på API så måste det ske genom en POST-metod, men i det följande exempel så sker det genom en GET-metod för att du ska kunna lättare förstå hur vår API är uppbyggd.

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