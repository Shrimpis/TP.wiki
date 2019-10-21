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

### Felhantering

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


_redigeraTextruta_:
```php
1.	$RID = $_POST['RID'];  
2.	$text = $_POST['text'];  
3.	$ordning = $_POST['ordning'];  
4.	$sql = "UPDATE textruta SET text = '{$text}' WHERE RID = $RID";  
5.	$sql2 = "UPDATE rutor SET ordning = $ordning WHERE RID = $RID";  
```
Variabler som används: **RID**, **text** och **ordning**.


_redigeraInlagg_:
```php
1.	$IID = $_GET['IID'];  
2.	$title = $_GET['titel'];  
3.	$sql = "UPDATE blogginlagg SET title = '{$title}' WHERE IID = $IID";  
```
Variabler som används: **IID** och **titel**.

_privatiseraBlogg_:
```php
1.	$Bid = $_POST['bloggid'];  
2.	$privat = $_POST['privat'];  
3.	$uppdateraBlogg = "UPDATE tjanst SET privat = '{$privat}' WHERE id = $Bid "; 
```
Variabler som används: **bloggid** och **privat**. privat är antingen 1 eller 0 (true eller false/ja eller nej). Denna funktion kan alltså både privatisera eller avprivatisera en blogg beroende på vilka värden man skickar med.

### Ta bort
Funktionen för att ta bort är uppdelad i fyra separata funktioner:

_tabortBlogg_:
```php
1.	$BID = mysqli_real_escape_string($conn, $_POST['BID']);  
2.	    $sql = "DELETE FROM blogg WHERE BID='{$BID}'";  
3.	    $sql2 = "DELETE FROM blogginlagg WHERE BID='{$BID}'";  
4.	  
5.	    $IIDarray = ($conn->query("SELECT IID from blogginlagg where BID ='{$BID}'"));  
6.	      
7.	    while($row = $IIDarray->fetch_assoc()){  
8.	        $IID= $row['IID'];  
9.	          
10.	        $sql3="DELETE FROM textruta WHERE IID=$IID";  
11.	        $sql4="DELETE FROM rutor WHERE IID=$IID";  
12.	        $sql5="DELETE FROM kommentar WHERE IID=$IID";  
13.	          
14.	        $conn->query($sql3);  
15.	        $conn->query($sql4);  
16.	        $conn->query($sql5);  
17.	          
18.	    }  
```
Variabler som används: **BID**.


_tabortInlagg_:
```php
1.	$IID = mysqli_real_escape_string($conn, $_POST['IID']);  
2.	$sql = "DELETE FROM blogginlagg WHERE IID='{$IID}'";  
3.	$sql2 = "DELETE FROM rutor WHERE IID='{$IID}'";  
4.	$sql3 = "DELETE FROM textruta WHERE IID='{$IID}'";  
5.	$sql5="DELETE FROM kommentar WHERE IID=$IID";  
```
Variabler som används: **IID**.


_tabortKommentar_:
```php
1.	$KID = mysqli_real_escape_string($conn, $_POST['KID']);  
2.	$sql = "DELETE FROM kommentar WHERE KID='{$KID}'";  
```
Variabler som används: **KID**.


_tabortTextruta_:
```php
1.	$RID = mysqli_real_escape_string($conn, $_POST['RID']);  
2.	$sql = "DELETE FROM rutor WHERE RID='{$RID}'";  
```
Variabler som används: **RID**.