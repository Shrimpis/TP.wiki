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
