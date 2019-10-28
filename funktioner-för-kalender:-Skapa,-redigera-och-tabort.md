### Introduktion
Alla dessa funktioner är uppbyggda med hjälp av _function_ i PHP. 
Varje funktion namnges enlig följande standard i sin respektive PHP-fil (skapa.php, redigera.php och tabort.php):

```php
1.	function tabortkalender(){  
2.	  
3.	}  
4.	  
5.	function tabortkalendersida(){  
6.	  
7.	}  
8.	  
9.	function skapaKalender(){  
10.	  
11.	}  

```



### Skapa
Funktionen skapa är uppdelad i flera separata funktioner:

_skapaKalender:_
```php
1.	$anvandarId = $_POST['anvandarId'];  
2.	$titel = $_POST['titel']; 
3.	$skapatjanst = "INSERT INTO tjanst(anvandarId,titel,privat) VALUES($anvandarId,'{$titel}',1)"; 
```
Variabler som används: **anvandarId** och **titel**. (Vilken användare som gör kalendern, kalendertiteln)

_skapaKalendersida:_
```php
1.	$anvandarId = $_POST['anvandarId'];  
2.	$kalenderId = $_POST['kalenderId'];
3.	$skapasida = "INSERT INTO kalendersida(anvandarId,kalenderId) VALUES($anvandarId,$kalenderId)"; 
```
Variabler som används: **anvandarId** och **kalenderId**. (Vilken användare som gör kalendern, kalendern som sidan är kopplad till.)

_skapaKalenderevent:_
```php
1.	$anvandarId = $_POST['anvandarId'];  
2.	$kalenderId = $_POST['kalenderId'];
3.      $titel = $_POST['titel'];
4.      $innehall = $_POST['innehall'];
5.      $start = $_POST['startTid'];
6.      $slut = $_POST['slutTid'];
3.	mysqli_query($conn,"INSERT INTO event(skapadAv,titel,innehall,startTid,slutTid) VALUES($anvandarId,'{$titel}','{$innehall}','{$start}','{$slut}')");
```
Variabler som används: **anvandarId**, **kalenderId**, **titel**, **innehall**, **startTid** och **slutTid**. (Vilken användare som gör eventet, kalendersida som eventet är kopplad till, titeln på eventet, en beskrivande text för eventet, tiden som eventet börjar och tiden som eventet slutar.)

### Redigera
Funktionen skapa är uppdelad i flera separata funktioner:

_aktiverEvent:_
```php
1.	$id = $_POST['id']; 
2.	if($aktiv==0){
             $sql= "UPDATE event SET aktiv = '1' WHERE id = $id ";
             $conn->query($sql);
             break;
        }
3.      else if($aktiv==1){
             $sql= "UPDATE event SET aktiv = '0' WHERE id = $id ";
             $conn->query($sql);
             break;
        }
```
Variabler som används: **id**. (id på event som skall aktiveras/inaktiveras).


_redigeraEvent:_
```php
1.	$id = $_POST['id']; 
2.	$titel = $_POST['titel'];
3.      $innehall = $_POST['innehall'];
4.      $startTid = $_POST['startTid'];
5.      $slutTid = $_POST['slutTid'];
6.           $sql= "UPDATE event SET aktiv = '1' WHERE id = $id ";
             $conn->query($sql);
   
```
Variabler som används: **id**, **titel**, **innehall**, **startTid**, **slutTid**. (id på event som skall redigeras).


### Tabort
Funktionen tabort är uppdelad i flera separata funktioner:

_tabortKalender:_
```php
1.	$tjanstId = $_POST['tjanstId']; 
2.	$sql = "DELETE FROM kalender WHERE tjanstId = '{$tjanstId}'";
```
Variabler som används: **tjanstId**. (tjanstId på kalendern som skall tas bort).

_tabortKalendersida:_
```php
1.	$sidId = $_POST['sidId']; 
2.	$sql = "DELETE FROM kalendersida WHERE id = '{$sidId}'";
```
Variabler som används: **sidId**. (id på kalendersidan som skall tas bort).

_tabortEvent:_
```php
1.	$id = $_POST['id']; 
2.	$sql = "DELETE FROM event WHERE id = '{$id}'";
```
Variabler som används: **id**. (id på event som skall tas bort).
