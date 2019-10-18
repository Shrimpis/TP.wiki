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
9.	function tabortTextruta(){  
10.	  
11.	}  

```

Funktionerna anropas via en URL med hjälp av en switch-case som kollar efter vilken funktion, _f_, som anropas:
```php
1.	switch($_POST['funktion']) {  
2.	    case 'tabortBlogg':  
3.	        tabortBlogg();  
4.	        break;  
5.	    case 'tabortInlagg';  
6.	        tabortInlagg();  
7.	        break;  
8.	    case 'tabortKommentar';  
9.	        tabortKommentar();  
10.	        break;  
11.	    case 'tabortTextruta';  
12.	        tabortTextruta();  
13.	        break;  
14.	    default:  
15.	        echo "ERROR: Något fel med URL-parametrarna för din begäran. Kontrollera dokumentationen.";  
16.	    }  
```

### Hur man gör ett anrop
Först måste funktionen väljas mellan _skapa.php_, _redigera.php_ och _tabort.php_. Därefter ska funktionens uppgift i t.ex. tabort.php väljas, alltså om man vill ta bort en blogg, kommentar eller ett inlägg osv. Till sist så måste variablerna som funktionen kräver skrivas i anropet. Dessa separeras med &-tecknet. 

Exempel på ett anrop:
localhost/tp/funktioner/**tabort.php**?**funktion**=**tabortBlogg**&BID=5

### Skapa
Funktionen skapa är uppdelad i flera separata funktioner:

_skapaBlogg:_
```php
1.	$UID = $_POST['UID'];  
2.	$title = $_POST['title'];  
3.	$skapaBlogg = "INSERT INTO blogg(title,UID) VALUES('{$title}',$usrid)";  
```
Variabler som används: **UID** och **title**. (Vilken användare som gör bloggen, bloggtiteln)
