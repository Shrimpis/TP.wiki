Alla dessa funktioner är uppbyggda med hjälp av function i JavaScript. Funktionerna ligger inuti visaBlogg.js-filen och heter som följande.

```js
1.	function init(){  
2.	  
3.	} 

4.      function next(){
5.
6.     }

7.      function createTitel(){
8.
9.      }

10.     function createInlagg(){
11.
12.     }

13.     function createSkribent(){
14.
15.     }

16.     function createKommentar(){
17.
18.     }

19.     function recurs(){
20.
21.     }

```

```html
1.       <script src="../js/visaBlogg.js"></script>

```
Javascript-filen kallas från visaBlogg.php med hjälp utav att använda fil vägen som källa.




### Funktioner 

Den viktigaste funktionen är init() och kallas på direkt när js-filen laddas in. 
I init() läses en del av en Json-sträng in från bloggjson.php där den hämtar värdena av bloggens ägare, antal flaggor och titeln på bloggen som finns som globala variabler. Efter det kallar Init() på fyra funktioner, createSkribent(), createFlagga(), createTitel() och next(). 

Alla "create" funktioner är uppbyggda på liknande sätt där de skapar en ny div, lägger in ett Json-värde i div:en och sätter div:en i sin respektive container-div på visaBlogg.php.

next() funktionen hämtar en Json som innehåller alla blogginlägg på den angivna bloggen. I sin tur kallar next() på två andra funktioner, createInlagg() och recurs().

recurs() funktionen kallar på sig själv om och om igen tills alla kommentarer på inlägget har skrivits ut.






















