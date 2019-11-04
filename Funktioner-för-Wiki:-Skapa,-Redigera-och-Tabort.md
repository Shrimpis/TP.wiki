
### Introduktion
Alla dessa funktioner är uppbyggda med hjälp av _function_ i PHP. 
Varje funktion namnges enlig följande standard i sin respektive PHP-fil (skapa.php, redigera.php och tabort.php):

```php
1.	function tabortWiki(){  
2.	  
3.	}  
4.	  
5.	function taborWikisida(){  
6.	  
7.	}  

```

Funktionerna anropas via en URL med hjälp av en switch-case som kollar efter vilken funktion, _f_, som anropas:
```php
1.	switch ($_POST['funktion']) {

            case 'tabortWiki':
                tabortWiki();
                break;
            case 'tabortWikisida':
                tabortWikisida();
                break;
            default:
                echo "ERROR: Något fel med URL-parametrarna för din begäran. Kontrollera dokumentationen.";
        }  
```

### Hur man gör ett anrop
Först måste funktionen väljas mellan _skapa.php_, _redigera.php_ och _tabort.php_. Därefter ska funktionens uppgift i t.ex. tabort.php väljas, alltså om man vill ta bort en wiki eller wikisida osv. Till sist så måste variablerna som funktionen kräver skrivas i anropet. Dessa separeras med &-tecknet. 

Exempel på ett anrop:
localhost/tp/funktioner/**tabort.php**?**funktion**=**tabortWiki**&wikiId=5

### Skapa
Funktionen "skapa" är uppdelad i flera separata funktioner:

_skapaWiki:_
```php
1.	$userid = $_POST['anvandarId']; 
2.      $title = $_POST['titel']; 
3.	$skapaTjanst = "INSERT INTO tjanst(titel, anvandarId, privat) VALUES('{$title}',$userid,0)";
4.      $skapaWiki = "INSERT INTO wiki(tjanstId) VALUES (". mysqli_insert_id($conn). ")";
  	
```
Variablerna som använda när man skapar ett wiki är **anvandarId** och **titel**. Du skickar med dessa genom en POST och med det sätts vem som gjorde sidan samt vad titeln på sidan är.


_skapaUppdatering:_
```php
1.      $wikiId = $_POST['wikiId'];
2.	$sidId = $_POST['sidId'];
3.	$bidragsGivare = $_POST['bidragsgivare'];
4.      $titel = $_POST['titel'];
5.      $innehall= $post['innehall'];
6.	if(($roll=="1" || $roll=="3") && $sidId==""){
            $sql= "INSERT INTO wikisidor(wikiId, godkantAv, bidragsgivare, titel, innehall, datum) 
            VALUES ('$wikiId','$bidragsGivare','$bidragsGivare', '$titel','$innehall','$date')";
            $conn->query($sql);
        }
7.      else if(($roll=="1" || $roll=="3") && $sidId==$sidaId){
            $sql= "UPDATE wikisidor SET godkantAv= '$bidragsGivare', bidragsgivare= '$bidragsGivare', 
            titel='$titel',innehall='$innehall',datum='$date' WHERE id=$sidId";
            $conn->query($sql);
        }
8.      else if(($roll!="1" || $roll!="3") && $sidId==""){
            $sql= "INSERT INTO wikiuppdatering(wikiId, sidId, bidragsgivare, titel, innehall, datum) 
            VALUES ('$wikiId','$sidId','$bidragsGivare', '$titel','$innehall','$date')";
            $conn->query($sql);
        }
9.      else{
            $sql= "INSERT INTO wikiuppdatering(wikiId, sidId, bidragsgivare, titel, innehall, datum) 
            VALUES ('$wikiId','$sidId','$bidragsGivare', '$titel','$innehall','$date')";
            $conn->query($sql);
        }
```
Variabler som används: **wikiId**, **sidId**, **bidragsgivare**, **titel**, **innehall**. (Vilken sida id i en wiki som ska redigeras/ skapas) denna funktion skapar en uppdatering, om man är en Admin så skapar den en sida direkt, denn funktion redigerar wikiSidan om sidId finns redan, om man inte skriver något på sidId så skapar den en ny sidId = 0 (om man inte är en Admin), annars skapar den en ny sida. Den tar inte bort dem helt.

_sokFalt:_
```php
1.	$sok = $_POST['sok']; 
2.	mysqli_query($conn,"SELECT * FROM wikisidor WHERE titel LIKE '%$sok%'");	
```
Variabler som används: **sok**. (Vilken wiki sida som skall sökas efter) denna funktion söker efter wiki sidan.


### Tabort
Funktionen "tabort" är uppdelad i flera separata funktioner:

_tabortWiki:_
```php
1.	$wikiId = $_POST['wikiId']; 
2.	$delTjanst = "DELETE FROM tjanst WHERE id='{$wikiId}'";
```
Variabler som används: **wikiId**. (Vilken wiki som skall tas bort) denna funktion tar bort wikin helt från systemet istället för att inaktivera den. Funktionen tar även bort alla objekt kopplade till wikin.

_tabortWikiSida:_
```php
1.	$sidId = $_POST["sidId"];
2.      $result = ($conn->query("SELECT * FROM wikisidor WHERE id = '{$sidId}'"));
```
Variabler som används: **sidId**. (Vilken sida på wikin som skall tas bort) denna funktion tar bort en sida från ett wiki.

### Redigera
Funktionen "redigera" är uppdelad i flera separata funktioner:

_godkannUppdatering:_
```php
1. $uppdateringId = $_POST['uppdateringid'];
2. $sidId = $_POST['sidId'];
3. $godkantAv = $_POST['godkantAv'];
4. if($sidId != 0){
$skickaVersion = "INSERT  INTO sidversion(sidId, godkantAv, bidragsgivare, titel, innehall, datum) VALUES((SELECT id FROM wikisidor WHERE id =  $sidId),
(SELECT godkantAv FROM wikisidor WHERE id =  $sidId), (SELECT bidragsgivare FROM wikisidor WHERE id =  $sidId), (SELECT titel FROM wikisidor WHERE id =  $sidId),
(SELECT innehall FROM wikisidor WHERE id =  $sidId), (SELECT datum FROM wikisidor WHERE id =  $sidId))";

$uppdateraSida = "UPDATE wikisidor SET godkantAv =  $godkantAv, bidragsgivare = (SELECT bidragsgivare FROM wikiuppdatering WHERE id =  $uppdateringId),
titel = (SELECT titel FROM wikiuppdatering WHERE id =  $uppdateringId), innehall = (SELECT innehall FROM wikiuppdatering WHERE id =  $uppdateringId),
datum = (SELECT datum FROM wikiuppdatering WHERE id =  $uppdateringId) WHERE id =  $sidId";

$taBortUppdatering = "DELETE  FROM wikiuppdatering WHERE id =  $sidId";

5. else  if($sidId == 0){
$nyWikiSida = "INSERT INTO wikisidor(wikiId, godkantAv, bidragsgivare, titel, innehall, datum) VALUES((SELECT wikiId FROM wikiuppdatering WHERE id =  $uppdateringId),
$godkantAv, (SELECT bidragsgivare FROM wikiuppdatering WHERE id =  $uppdateringId), (SELECT titel FROM wikiuppdatering WHERE id =  $uppdateringId),
(SELECT innehall FROM wikiuppdatering WHERE id =  $uppdateringId), (SELECT datum FROM wikiuppdatering WHERE id =  $uppdateringId))";
```
Variablerna som används är **uppdateringid**, **sidId** och **godkantAv**. Denna funktion bestämmer om en uppdatering som en användare har gjort godkänns och blir den aktuella sidan eller skapar en helt ny sida. Om sidId kommer upp som **0** så räknas uppdateringen som att en användare vill skapa en ny sida på ett wiki. Om sidId har ett värde över noll så är uppdateringen en ny version av en sida. Om dessa godkänns av en admin/superadmin så kommer uppdateringen gå igenom och antingen uppdatera den respektive sidan(Den före detta sidan flyttas till sidversion och sidan uppdateras samt uppdateringen tas bort från uppdateringstabellen). Om en ny sida skapas så blir den bara en helt ny sida i sidtabellen och uppdateringen tas bort från uppdateringstabellen.

_nekauppdatering:_
```php
5.	$sidID = $_POST['sidId'];
6.	$nekadAv = $_POST['nekadAv'];
7.      $anledning = $_POST['anledning'];
8.	$nekaUppdatering = "INSERT INTO nekadwikiuppdatering(sidId, bidragsgivare, nekadAv, titel, innehall, anledning, datum) VALUES('$sidID', '$bidragsgivare', '$nekadAv', '{$titel}', '{$innehall}', '{$anledning}', '$datum')";
```
Variabler som används: **sidId**, **nekadAv** och **anledning**. (Vilken uppdaterings som skall nekas) denna funktion lägger till en uppdatering i nekadeuppdateringar tabellen. Den tar inte bort dem helt.

_doljwiki:_
```php
9.	$wikiId = $_POST['wikiId']; 
10.	if($dolt==0){$conn->query("UPDATE wiki SET dolt=1 WHERE tjanstId = '{$wikiId}'");}
11.	else if($dolt==1){$conn->query("UPDATE wiki SET dolt=0 WHERE tjanstId = '{$wikiId}'");}
```
Variabler som används: **wikiId**. (Vilken wiki som skall döljas) denna funktion döljer wikin, den tar inte bort något.


_doljWikiSida:_
```php
12.	$id = $_POST['id']; 
13.	if($dolj==0){$conn->query("UPDATE wikisidor SET dolt=1 WHERE id = '{$id}'");}
14.	else if($dolj==1){$conn->query("UPDATE wikisidor SET dolt=0 WHERE id = '{$id}'");}
```
Variabler som används: **id**. (Vilken wiki sida som skall döljas) denna funktion döljer wiki sidan, den tar inte bort något.

_lasaSida:_
```php
15.	$id = $_POST['id']; 
16.	if($lasa==0){$conn->query("UPDATE wikisidor SET wikisidor.last=1 WHERE id = '{$id}'");}
17.	else if($lasa==1){$conn->query("UPDATE wikisidor SET wikisidor.last=0 WHERE id = '{$id}'");}
```
Variabler som används: **id**. (Vilken wiki sida som skall låsas) denna funktion låser wiki sidan, den tar inte bort något.

_privatiseraWiki_:
```php
18.	$WikiId = $_POST['WikiId']; 
19.	$privat = $_POST['privat'];  
20.      $result = $conn->query("SELECT * FROM Wiki where id= $WikiId ");
21.	     if($privat==1){
                    $uppdateraTjanst = "UPDATE tjanst SET privat = '0' WHERE id = $tjanstId ";
                    $conn->query($uppdateraTjanst);
                    hantering('202','wikin är privat');
                }
22.          else if($privat==0){
                    $uppdateraTjanst = "UPDATE tjanst SET privat = '1' WHERE id = $tjanstId ";
                    $conn->query($uppdateraTjanst);
                    hantering('202','wikin är öppet');
                }
23.          else{
                    hantering('400','kunde ej exkvera');
                } 
            }
24.          else{
                hantering('400','något har gått fel med anvandare');
            }
```
Variabler som används: **WikiId**. privat är antingen 1 eller 0 (true eller false). Denna funktion kan alltså både privatisera eller avprivatisera en wiki beroende på vilka värden man skickar med.