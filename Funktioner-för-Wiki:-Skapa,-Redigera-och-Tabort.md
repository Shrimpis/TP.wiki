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
8.	  
9.	function tabortTjanst(){  
10.	  
11.	}  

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

### skapa
Funktionen "skapa" är uppdelad i flera separata funktioner:

_nekauppdatering:_
```php
1.	$sidID = $_POST['sidId'];
2.	$denying_me_the_rank_of_master = $_POST['denier'];
3.      $its_reason_then = $_POST['reason'];
4.	$nekaUppdatering = "INSERT INTO nekadwikiuppdatering(sidId, bidragsgivare, nekadAv, titel, innehall, anledning, datum) VALUES('$sidID', '$badcontributor', '$denying_me_the_rank_of_master', '{$titel}', '{$innehall}', '{$its_reason_then}', '$datum')";
```
Variabler som används: **sidId**, **denier** och **reason**. (Vilken uppdaterings som skall nekas) denna funktion lägger till en uppdatering i nekadeuppdateringar tabellen. Den tar inte bort dem helt.

### Tabort
Funktionen "tabort" är uppdelad i flera separata funktioner:

_tabortWiki:_
```php
1.	$wikiId = $_POST['wikiId']; 
2.	$delTjanst = "DELETE FROM tjanst WHERE id='{$wikiId}'";
3.	$delwiki = "DELETE FROM wiki WHERE tjanstId='{$wikiId}'";
4.      $delsida = "DELETE FROM wikisidor WHERE wikiId='{$wikiId}'"; 
```
Variabler som används: **wikiId**. (Vilken wiki som skall tas bort) denna funktion tar bort wikin helt från systemet istället för att inaktivera den.

_tabortWikiSida:_
```php
1.	$sidId = $_POST["sidId"];
2.      $result = ($conn->query("SELECT * FROM wikisidor WHERE id = '{$sidId}'"));
```
Variabler som används: **sidId**. (Vilken sida på wikin som skall tas bort) denna funktion tar bort en sida från en wiki och lägger in den i sidhistoriken.

### redigera
Funktionen "redigera" är uppdelad i flera separata funktioner:

_hidewiki:_
```php
1.	$wikiId = $_POST['wikiId']; 
2.	if($dolt==0){$conn->query("UPDATE wiki SET dolt=1 WHERE tjanstId = '{$wikiId}'");}
3.	else if($dolt==1){$conn->query("UPDATE wiki SET dolt=0 WHERE tjanstId = '{$wikiId}'");}
```
Variabler som används: **wikiId**. (Vilken wiki som skall döljas) denna funktion döljer wikin, den tar inte bort något.


_doljSida:_
```php
1.	$id = $_POST['id']; 
2.	if($dolj==0){$conn->query("UPDATE wikisidor SET dolt=1 WHERE id = '{$id}'");}
3.	else if($dolj==1){$conn->query("UPDATE wikisidor SET dolt=0 WHERE id = '{$id}'");}
```
Variabler som används: **id**. (Vilken wiki sida som skall döljas) denna funktion döljer wiki sidan, den tar inte bort något.

_lasaSida:_
```php
1.	$id = $_POST['id']; 
2.	if($låsa==0){$conn->query("UPDATE wikisidor SET wikisidor.last=1 WHERE id = '{$id}'");}
3.	else if($låsa==1){$conn->query("UPDATE wikisidor SET wikisidor.last=0 WHERE id = '{$id}'");}
```
Variabler som används: **id**. (Vilken wiki sida som skall låsas) denna funktion låser wiki sidan, den tar inte bort något.