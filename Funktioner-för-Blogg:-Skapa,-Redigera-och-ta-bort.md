### Innehållsförteckning
* [Introduktion](https://github.com/Shrimpis/TP/wiki/Funktioner-f%C3%B6r-Blogg:-Skapa,-Redigera-och-ta-bort#introduktion)

  - [Hur man gör ett anrop](https://github.com/Shrimpis/TP/wiki/Funktioner-f%C3%B6r-Blogg:-Skapa,-Redigera-och-ta-bort#hur-man-g%C3%B6r-ett-anrop)

  - [Felhantering](https://github.com/Shrimpis/TP/wiki/Funktioner-f%C3%B6r-Blogg:-Skapa,-Redigera-och-ta-bort#felhantering)

* [Skapa](https://github.com/Shrimpis/TP/wiki/Funktioner-f%C3%B6r-Blogg:-Skapa,-Redigera-och-ta-bort#skapa)

* [Redigera](https://github.com/Shrimpis/TP/wiki/Funktioner-f%C3%B6r-Blogg:-Skapa,-Redigera-och-ta-bort#redigera)

* [Ta bort](https://github.com/Shrimpis/TP/wiki/Funktioner-f%C3%B6r-Blogg:-Skapa,-Redigera-och-ta-bort#ta-bort)


***


### Introduktion
Alla dessa funktioner är uppbyggda med hjälp av _function_ i PHP. 
Varje funktion namnges enlig följande standard i sin respektive PHP-fil (skapa.php, redigera.php och tabort.php):

```php
1.	function tabortBlogg(){  
2.	  
3.	}  
4.	  
5.	function tabortInlagg(){  
6.	  
7.	}  
8.	  
9.	function skapaKommentar(){  
10.	  
11.	}  

```

Funktionerna anropas via en URL med hjälp av en switch-case som kollar efter vilken funktion, _funktion_, som anropas:
```php
1.	        switch ($_POST['funktion']) {
2.            case 'skapaBlogg':
3.                skapaBlogg();
4.               break;
5.            case 'skapaInlagg':
6.                skapaInlagg();
7.                break;
8.            case 'skapaKommentar':
9.                skapaKommentar();
10.               break;
11.           case 'skapaSokning':
12.               skapaSokning();
13.               break;
14.           case 'gillaInlagg':
15.               gillaInlagg();
16.               break;
17.           case 'flaggaBlogg':
18.               flaggaBlogg();
19.               break;
20.           case 'flaggaKommentar':
21.               flaggaKommentar();
22.               break;
23.           case 'sokfalt':
24.               sokFalt();
25.               break;
26.           default:
27.               echo "ERROR: Något fel med URL-parametrarna för din begäran. Kontrollera dokumentationen.";
28.       }
```

### Hur man gör ett anrop
Först måste funktionen väljas mellan _skapa.php_, _redigera.php_ och _tabort.php_. Därefter ska funktionens uppgift i t.ex. tabort.php väljas, alltså om man vill ta bort en blogg, kommentar eller ett inlägg osv. Till sist så måste variablerna som funktionen kräver skrivas i anropet. Dessa separeras med &-tecknet.

Exempel på ett anrop:

localhost/tp/Blogg/funktioner/**tabort.php**?**funktion**=**tabortBlogg**&BID=5


Nedan finns ett exempel på ett form som skapar en blogg:

```php
1.  <form action="funktioner/skapa.php" method="POST">
2.  	<input type='hidden' name='funktion' value='skapaBlogg'/>
3.	<input type='hidden' name='anvandarId' value='2'/>
4.  	Bloggens namn<input type="text" name="Titel">
5.  	<input type="submit" value="Skapa Blogg">
6.  </form>

```
Här används _input type=hidden_ för att skicka med vilken funktion som man anropar, just nu så kommer funktionen _skapaBlogg_ i _skapa.php_ att anropas med _anvandarId_ och _titel_.

### Felhantering
Varje funktion returnerar antingen ett svar eller ett felmeddelande i form av ett JSON-objekt. Nedan finns ett exempel på ett svar. JSON-objektet består av fyra *keys* som har var sitt *value*. Först i svaret finns en statuskod, här är den *202* som står för att funktionen har accepterats korrekt utan problem, sedan *status* som beskriver statuskoden kortfattat, därefter kommer *msg* som beskriver vad funktionen har gjort. Till sist så kommer de värden som har matats in att visas i en *array* , här visas de under *comment*.

Ett felmeddelande fungerar på samma sätt, den enda skillnaden är att koden inte är 2xx. För mer information om statuskoder se [här](https://github.com/Shrimpis/TP/wiki/Statuskoder).


```php
1.  if(mysqli_query($conn, $sql)){
2.  $tabortKommentarJson = array(
3.  	'code'=> '202',
4.  	'status'=> 'Accepted',
5.  	'msg' => 'Comment deleted',
6.  	'comment' => array(
7.  	'commentid'=>$kommentarId
8.  	)
9.  );
10.
11.  echo json_encode($tabortKommentarJson);

```

Svaret på denna funktion kommer att se ut så här:

**{"code":"202","status":"Accepted","msg":"Comment deleted","comment":{"commentid":"1"}}**


### Skapa
Funktionen skapa är uppdelad i flera separata funktioner:

_skapaBlogg:_
```php
1.	$anvandarId = $_POST['anvandarId'];  
2.	$title = $_POST['Title'];  
3.	$skapaBlogg = "INSERT INTO blogg(title,anvandarId) VALUES('{$title}',$usrid)";  
```
Variabler som används: **anvandarId** och **Title**. (Vilken användare som gör bloggen, bloggtiteln)


_skapaInlagg:_
```php
1.  $bloggID= $_POST['bloggId'];
2.  $title= $_POST['title'];
3.  $innehall= $_POST['innehall'];
4.  $date= date("Y-m-d H:i");
5.  $sql= "INSERT INTO blogginlagg(bloggId, titel, innehall, datum) VALUES ('$bloggID','$title','$innehall','$date')";
```
Variabler som används: **bloggId**,**innehall** och **title**.


För att kunna använda blogginlägg funktionen som skickar blogginlägg data till databasen, så måste man mata in (BID (blogg ID för bloggen som inlägget skall läggas in på),titel på inlägg).


_skapaKommentar:_
```php
1.	$anvandarId = mysqli_real_escape_string($conn, $_POST['anvandarId']);
2.	$inlaggsId = mysqli_real_escape_string($conn, $_POST['inlaggsId']);  
3.	$text = mysqli_real_escape_string($conn, $_POST['text']);
4.	$hierarchyID = mysqli_real_escape_string($conn, $_POST['hierarchyID']);  
5.	$skapaKommentar = "INSERT INTO kommentar (anvandarId, inlaggId, hierarkiId, innehall) VALUES ('$anvandarId', '$inlaggsId', '$hierarchyID', '{$text}')"; 
```
Variabler som används: **anvandarId**, **inlaggsId**, **text** och **heirarchyID**. (användaren som kommenterar, Inlägget som kommentaren kommenteras på, kommentarstext, HierarchyID är id’t på kommentaren som man svarar på. Om HierarchyID = 0 är det kommenterat på inlägget. Annars tillhör det en kommentar.)


_flaggaBlogg_:
```php
1.	$Bloggid = $_POST['bloggid']; 
2.	$anvandarId = $_POST['anvandarID'];  
3.	$flagga = "INSERT INTO flaggadblogg(anvandarId, bloggId) VALUES ('{$anvandarId}', '{$Bloggid}')";
4.      $redan_flaggat = mysqli_query($conn, "SELECT anvandarId FROM flaggadblogg WHERE anvandarId='$anvandarId' AND bloggId='$Bloggid'");

```
variabler som används: **bloggid** och **anvandarID**. funktionen tar reda på om användaren redan har flaggat bloggen, och om den har det så händer inget. 

_flaggaKommentar_:
```php
1.	$komid = $_POST['kommentarsid']; 
2.	$anvandarId = $_POST['anvandarID'];  
3.	$flagga = "INSERT INTO flaggadkommentar(anvandarId, kommentarId) VALUES ('{$anvandarId}', '{$komid}')";
4.      $redan_flaggat = mysqli_query($conn, "SELECT anvandarId FROM flaggadkommentar WHERE anvandarId='$anvandarId' AND kommentarId='$komid'");

```
variabler som används: **kommentarsid** och **anvandarID**. funktionen tar reda på om användaren redan har flaggat kommentaren, och om den har det så händer inget. Precis som flaggaBlogg men med kommentar.


_sokFalt:_
```php
1.	$sok = $_POST['sok']; 
2.	mysqli_query($conn,"SELECT * FROM blogginlagg WHERE titel LIKE '%$sok%'");	
```
Variabler som används: **sok**. (Vilken blogg inlägg som skall sökas efter) denna funktion söker efter blogg inlägg.


### Redigera
Funktionen redigera är uppdelad i fyra separata funktioner:

_redigeraBlogg_:
```php
1.	$bloggId = $_POST['bloggId'];  
2.	$title = $_POST['titel'];  
3.	$sql = "UPDATE blogg SET title = '{$title}' WHERE BID = $bloggId";
```
Variabler som används: **bloggId** och **title**.


_redigeraKommentar_:
```php
1.	$kommentarId = $_POST['kommentarId'];  
2.	$text = $_POST['text'];  
3.	$sql = "UPDATE kommentar SET text = '{$text}' WHERE id = $kommentarId";  
```
Variabler som används: **kommentarId** och **text**.

_redigeraInlagg_:
```php
1.	$inlaggsId = $_POST['inlaggsId']; 
2.	$title = $_GET['titel'];  
3.      $innehall = $_POST['innehall'];
4.	$uppdateraInlagg = "UPDATE blogginlagg SET titel = '{$title}', innehall = '{$innehall}' WHERE id = $inlaggsId "; 
```
Variabler som används: **inlagssId** och **titel**.

_privatiseraBlogg_:
```php
1.	$bloggId = $_POST['bloggId'];  
2.	$privat = $_POST['privat'];  
3.      $result = $conn->query("SELECT * FROM blogg where id= $bloggId ");
4.	$uppdateraTjanst = "UPDATE tjanst SET privat = '{$privat}' WHERE id = $tjanstId ";
```
Variabler som används: **bloggid** och **privat**. privat är antingen 1 eller 0 (true eller false). Denna funktion kan alltså både privatisera eller avprivatisera en blogg beroende på vilka värden man skickar med.

_censureraKommentar_:
```php
1.	$id = $_POST['id'];   
2.	$sql= "UPDATE kommentar SET censurerad = '1' WHERE id = $id ";
```
Variabler som används: **id**. id är kommentarsId. Om kommentaren redan är censurerad avcensureras den. Denna funktion kan alltså både censurera eller avcensurera
### Ta bort
Funktionen för att ta bort är uppdelad i fyra separata funktioner:

_tabortBlogg_:
```php
1.	$bloggId = $_POST['bloggId'];
2.	    $delTjanst = "DELETE FROM tjanst WHERE id='{$bloggId}'";  
3.	    $delBlogg = "DELETE FROM blogg WHERE tjanstId='{$bloggId}'";
4.	    $delInlagg = "DELETE FROM blogginlagg WHERE bloggId='{$bloggId}'";
5.	    $IIDarray = ($conn->query("SELECT id FROM blogginlagg WHERE bloggId ='{$bloggId}'"));
6.	    $delKommentar="DELETE FROM kommentar WHERE inlaggId=$inlaggsId";
```
Variabler som används: **bloggId**. Denna funktion tarbort bloggen, alla dess blogginlägg, alla kommentarer på de blogginläggen och gillningar.


_tabortInlagg_:
```php
1.	$inlaggsId = mysqli_real_escape_string($conn, $_POST['inlaggsId']);  
2.	$delInlagg = "DELETE FROM blogginlagg WHERE id='{$inlaggsId}'";  
3.	$delKommentar = "DELETE FROM kommentar WHERE inlaggId=$inlaggsId"; 
4.      $delLike="DELETE FROM gillningar WHERE inlaggId=$inlaggsId";
```
Variabler som används: **inlaggsId**.


_tabortKommentar_:
```php
1.	$kommentarId = mysqli_real_escape_string($conn, $_REQUEST['kommentarId']);
2.	$sql = "DELETE FROM kommentar WHERE id in ($deleteID)";
```
Variabler som används: **kommentarId**. Denna funktion tar bort kommentaren vars id skickas till den och alla kommentarer som svarade på den kommentaren och alla kommentarer som svarade på dem som svarade osv... tills alla kommentarer i den tråden är borttagna.

