Alla dessa funktioner är uppbyggda med hjälp av function i JavaScript. Funktionerna ligger inuti visaWiki.js-filen och heter som följande:

```js
1.	function init(){  
2.	  
3.	} 

4.      function createWiki(){
5.
6.      }

7.      function getTitel(){
8.
9.      }

10.     function getAdmin(){
11.
12.     }

13.     function getSida(){
14.
15.     }

```


JavaScript filen anropas genom en html-fil med hjälp av en script-klämma.

```html
1.       <script src="js/visaWiki.js"></script>

```

### Funktionerna 

Den viktigaste funktionen är init() och kallas på direkt när JavaScript filen laddas in.
I init() läses en Json sträng in från wikijson.php samt kallas även createWiki().



_createWiki():_
```js
1.    getTitel();
2.    getAdmin();
3.    for(let i = 0; i < jsonData.wiki.sidor.length; i++) {
4.        getSida(i);
5.    }
```
createWiki() kallar alla andra funktioner för att skapa hela wikin. Notera att getSida() kallas genom en for-loop för att skriva ut alla resultat som hittas ur Json strängen.


_getTitel:_
```js
1.    let body = document.getElementById("headerContainer");
2.    let element = document.createElement("h2");
3.    let div = document.createElement("div");

4.    let titel = document.createTextNode(jsonData.wiki.titel);
5.    element.appendChild(titel);
6.    div.appendChild(element);
7.    body.appendChild(div);

```
getTitel() hämtar titeln på wikin genom Json strängen och lägger den i en div på visaBlogg.html med id "headerContainer".



_getAdmin:_
```js
1.    let body = document.getElementById("adminContainer");
2.    let element = document.createElement("p");
3.    let div = document.createElement("div");

4.    let admin = document.createTextNode(jsonData.wiki.anvandarnamn);
5.    element.appendChild(admin);
6.    div.appendChild(element);
7.    body.appendChild(div);

```
getAdmin() hämtar användarnamnet på administratören till sidan, ägaren av sidan, genom Json strängen och lägger den i visaWiki.html i div:en med id "adminContainer".



_getSida():_
```js
1.    let body = document.getElementById("sidaContainer");
2.    let element = document.createElement("h4");
3.    let div = document.createElement("div");
4.    let titel = document.createTextNode(jsonData.wiki.sidor[i].titel)
5.    element.appendChild(titel);
6.    div.appendChild(element);
7.    body.appendChild(div);

´´´
Denna del av getSida() hämtar alla sidor och skriver ut titeln till sidorna. 


```js
1.    let element2 = document.createElement("p")
2.    let div2 = document.createElement("div");
3.    let innehall = document.createTextNode(jsonData.wiki.sidor[i].innehall);
4.    element2.appendChild(innehall);
5.    div2.appendChild(element2);
6.    body.appendChild(div2);

```
Denna del av getSida() hämtar alla sidornas innehåll och skriver ut dem i den respektive div:en.


```js
1.    let element4 = document.createElement("p");
2.    let div4 = document.createElement("div");
3.    let bidragsgivare = document.createTextNode("Bidragare: " + jsonData.wiki.sidor[i].bidragsgivareNamn + "    
4.                                                 Godkännare: " + jsonData.wiki.sidor[i].godKantAvNamn);
5.    element4.appendChild(bidragsgivare);
6.    div4.appendChild(element4);
7.    body.appendChild(div4);

```
Denna del av getSida() hämtar sidornas bidragsgivare och den användare som godkände inlägget. 






