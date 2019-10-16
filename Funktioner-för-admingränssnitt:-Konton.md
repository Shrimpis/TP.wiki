### Introduktion
Alla dessa funktioner är uppbyggda med hjälp av _function_ i PHP. 
Varje funktion namnges enlig följande standard i sin respektive PHP-fil (skapa.php, redigera.php och tabort.php):

```php
1.	function skapaKommentar(){  
2.	  
3.	}  


```

Funktionerna anropas via en URL med hjälp av en switch-case som kollar efter vilken funktion, _f_, som anropas:
```php
1.	switch($_POST['funktion']) {  
2.	    case 'skapaKommentar':  
3.	        skapaKommentar();  
4.	        break;  
5.	    
14.	    default:  
15.	        echo "ERROR: Något fel med URL-parametrarna för din begäran. Kontrollera dokumentationen.";  
16.	    }  
```

### Hur man gör ett anrop
Först måste funktionen väljas mellan _skapa.php_, _redigera.php_ och _tabort.php_. Därefter ska funktionens uppgift i t.ex. tabort.php väljas, alltså om man vill ta bort en blogg, kommentar eller ett inlägg osv. Till sist så måste variablerna som funktionen kräver skrivas i anropet. Dessa separeras med &-tecknet. 

Exempel på ett anrop:
localhost/tp/Konton/funktioner/**skapa.php**?**funktion**=**skapakommentar**&anamn=pizzaboi

### Skapa
Funktionen skapa är uppdelad i separata funktioner:

_skapaKommentar:_
```php
1.	$username= $_POST['uname'];  
2.	$password = slumplosen(10); 
3.	$sql= "INSERT INTO anvandare(anamn, losenord) VALUES ('$username','$password')";  
```
Variabler som används: **anamn**. (användarnamnet). Lösenord slumpas av funktionen till ett 10 teckens lösenord


_skapaKonto:_
```php
1.  $username = $_POST['anamn'];
2.  $rollid = $_POST['rollid'];
3.  $sql = "INSERT INTO anvandare(anamn, losenord) VALUES ('$username','$password')";
4.  $sql2 = ("INSERT INTO anvandarroll(anvandarid,rollid) VALUES ($USID,$rollid)");
```
Variabler som används: **anamn** och **rollid**. anamn är användarnamn och rollid är id't på rollen som användaren ska ha (ex admin=2).


