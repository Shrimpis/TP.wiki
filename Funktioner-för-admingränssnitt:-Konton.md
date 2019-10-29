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
Funktionen skapa är uppdelad i flera funktioner, men bara 1 anropas utifrån:




_skapaKonto:_
```php
1.  $username = $_POST['anamn'];
2.  $rollid = $_POST['rollid'];
3.  $sql = "INSERT INTO anvandare(anamn, losenord) VALUES ('$username','$password')";
4.  $sql2 = ("INSERT INTO anvandarroll(anvandarid,rollid) VALUES ($USID,$rollid)");
```
Variabler som används: **anamn** och **rollid**. anamn är användarnamn och rollid är id't på rollen som användaren ska ha (ex admin=2). Lösenord slumpas av funktionen till ett 10 teckens lösenord

### redigera
Funktionen redigera är uppdelad i separata funktioner:

_redigeraKonto:_
```php
1.	$anvandarid = $_POST['anvandarid'];
2.	$anamn = $_POST['anamn'];
3.      $losenord = $_POST['losenord']; 
4.	 
5.	$fnamn = $_POST['fnamn'];
6.      $enamn = $_POST['enamn'];
7.      $email = $_POST['email']; 
```
Variabler som används: **anvandarid,anamn,losenord,fnamn,enamn,email**. (användarens id, det nya användarnamnet, det nya lösenordet, det nya förnamnet, det nya efternamnet, det nya emailet. Om man bara vill redigera en eller några få av dessa data så behöver man bara skicka med ny data så ändras bara dem som får ny data). 

_redigeraRoll:_
```php
1.  $anvandarid = $_POST['anvandarId'];
2.  $rollid = $_POST['rollid'];

```
Variabler som används: **anvandarId** och **rollid**. anvandarId är användarens unika id och rollid är id't på rollen som användaren ska ha (ex admin=2, gast=5). båda skall endast ha ett nummer.

### tabort
Funktionen tabort är uppdelad i separata funktioner:

_tabortKonto:_
```php
1.	$UID = mysqli_real_escape_string($conn, $_POST['anvandarid']);
2.	$delkonto = "UPDATE anvandare SET aktiv = false WHERE id='{$UID}'";
```
Variabler som används: **UID**. (användarens id). Denna funktion tar inte bort en användare utan sätten den som inaktiv så att den inte kan använda några tjänster men fortfarande existerar i databasen. Detsamma med allt som den gjort.

_harddelkonto:_
```php
1.  $UID = mysqli_real_escape_string($conn, $_POST['anvandarid']);
2.  $delkonto = "DELETE FROM anvandare WHERE id ='{$UID}'";

```
Variabler som används: **anvandarId**. anvandarId är användarens unika id. Denna funktion tar bort alla spår av en användare från databasen, den tar även bort allt den gjort på olika tjänster. Denna funktion är meningen att man ska göra på en okontrollerbar superadmin som bryter mot EULAn. Däremot är det upp till the_provider att bestämma vem som får tillgång till den (att ge en superadmin eller vanlig användare tillgång till denna funktion rekommenderas INTE då den är gjort specifikt för the provider!).