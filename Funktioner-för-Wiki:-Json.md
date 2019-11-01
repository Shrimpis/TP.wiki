# Json

### post användning

**wiki**="_id på den wiki som ska visas_"

Detta kommer hämta Wikin med hjälp av wiki id. detta går bara om du är ägare till wikin. om du inte är äggare så får du error vid hämtning av data.

Den innehåller **anvandarnamn**, **privat**, **titel** och en array som heter **sidor**. den innehåller **bidragsgivare**, **datum**, **godkantAv**, **godKantAvNamn**, **id**, **innehall** och **titel**.

***

om inget inmatning mer en det från api så hämtas alla wikis.

Detta kommer hämta alla wikis som den användaren äger.

Den innehåller **anvandarnamn** och en array som heter **wiki**, denna array innehåller **privat** och **titel**.

***

sidId="id för sidan"
detta är för att visa alla **sidversioner** för en wiki sida.
man får en arrary som innehåller **bidragsgivare**, **datum**, **godkantAv**, **id**, **innehall**, **id** och **titel**.
 

### exempel på hur man hämtar json från javascript
```js 
    function init(){
                var xhttp = new XMLHttpRequest();

                xhttp.onreadystatechange = function() {
                if (this.readyState == 4 && this.status == 200) {
                    //var json=JSON.parse(this.responseText);
                    console.log(this.responseText);
                }
                };
                xhttp.open("post", "../../api.php", true);
                xhttp.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
                xhttp.send("nyckel=JIOAJWWNPA259FB1&tjanst=wiki&typ=JSON");//anvandare=1&blogg=1
   }
```





