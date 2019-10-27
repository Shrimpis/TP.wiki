# json

### url användning

Wiki/json/wikijson.php?**anvandare**="_id för användaren_"&**wiki**="_id på den wiki som ska visas_"

Detta kommer hämta Wikin med hjälp av wiki id. detta går bara om du är ägare till wikin. om du inte är äggare så får du error vid hämtning av data.

Den innehåller **anvandarnamn**, **privat**, **titel** och en array som heter **sidor**. den innehåller **bidragsgivare**, **datum**, **godkantAv**, **godKantAvNamn**, **id**, **innehall** och **titel**.

***

Wiki/json/wikijson.php?**anvandare**="_id för användaren_"

Detta kommer hämta alla wikis som den användaren äger.

Den innehåller **anvandarnamn** och en array som heter **wiki**, denna array innehåller **privat** och **titel**.

***

Wiki/json/sidversion.php?sidId="id för sidan"
detta är för att visa alla **sidversioner** för en wiki sida.
man får en arrary som innehåller **bidragsgivare**, **datum**, **godkantAv**, **id**, **innehall**, **id** och **titel**.
 
### exempel på hur man hämtar json från javascript
```js 
    function init(){
                var xhttp = new XMLHttpRequest();

                xhttp.onreadystatechange = function() {
                if (this.readyState == 4 && this.status == 200) {
                    var json=JSON.parse(this.responseText);
                    console.log(json);//visar allt i json som en array.
                    console.log(json.titel);
                }
                };
                xhttp.open("GET", "wikijson.php?anvandare=1", true);
                xhttp.send();
     }
```





