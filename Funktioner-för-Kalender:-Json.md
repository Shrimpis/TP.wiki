### Json

**POST Användning.**

kalender='_kalender id_'

json som hämtas ger **anvandarnamn**, **titel**, **privat** och en array som heter **sidor** sidor innehåller **id** och **anamn**

**json** är ett exempel namn på den variabel som skapas med json.

**json.anamn** används för att veta namnet på ägaren för kalendern.

**json.privat** är alltid 0 för en kalender är alltid privat.

**json.sidor[0].id** är det nummer som används för att hitta allt som finns i en kalendersida. kan användas i den json nedanför den är **kalenderSida**.


**json.sidor[0].anamn** namnet på skaparen av kalendersidan

***

kalenderSida='kalenderSidans id'

json ger **anamn** och en array som heter **event** den innehåller alla event. varje event har **aktiv**, **id**, **innehall**, **skapadAv**, **startTid**, **slutTid**, **titel**

***

om inga inputs är satta så kommer alla kalendrar för den användare som äger nyckeln fram. denna json inehåller allt som behövs för att använda de jsons åvanför. man får **id**, **titel** och **privat**

***


``` js
function init(){
                var xhttp = new XMLHttpRequest();

                xhttp.onreadystatechange = function() {
                if (this.readyState == 4 && this.status == 200) {
                    var json=JSON.parse(this.responseText);
                    console.log(json);
                    console.log(json.titel);
                }
                };
                xhttp.open("post", "../../api.php", true);
                xhttp.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
                xhttp.send("nyckel=JIOAJWWNPA259FB&tjanst=kalender&typ=JSON");
}
```
