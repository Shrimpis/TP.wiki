Alla dessa funktioner är uppbyggda med hjälp av function i JavaScript. Funktionerna ligger inuti visaKalender.js-filen och heter som följande.

```js
1.	function init(){  
2.	  
3.	} 

4.      function next(){
5.
6.     }

7.      function getTitel(){
8.
9.      }

10.     function getAgare(){
11.
12.     }

13.     function getEvent(){
14.
15.     }

```

```html
1.       <script src="../js/visaKalender.js"></script>

```
Javascript-filen kallas från visaKalender.php med hjälp utav att använda fil vägen som källa.




### Funktioner 

Den viktigaste funktionen är init() och kallas på direkt när js-filen laddas in. 
I init() läses en del av en Json-sträng in från kalenderjson.php där den hämtar värdena av kalenderns namn. Efter det kallar Init() på två funktioner getTitel() och next(). 

Alla "get" funktioner är uppbyggda på liknande sätt där de skapar en ny div, lägger in ett Json-värde i div:en och sätter div:en i sin respektive container-div på visaKalender.php.

next() funktionen hämtar en Json som innehåller alla event på den angivna kalendern. I sin tur kallar next() på två andra funktioner, getAgare() och getEvent().







