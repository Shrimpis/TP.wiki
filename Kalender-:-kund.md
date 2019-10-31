# hur man använder Kalendertjänster #
## Skapa ##

#### skapaKalender ####
_POST_: /api.php 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|tjanst=Kalender|String|tjänsten som du vill ha tag på är kalender|
|typ=funktion|String|Specifierar att du vill ha en funktion|
|handling=skapa|String|vilken funktionstyp du vill ha|
|funktion=skapaKalender|String|vilken funktion du vill ha|

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|anvandarId|int|användaren som äger Kalendern|
|titel|String|titel på Kalendern|
 

 
#### skapaKalendersida ####
_POST_: /api.php 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|tjanst=Kalender|String|tjänsten som du vill ha tag på är kalender|
|typ=funktion|String|Specifierar att du vill ha en funktion|
|handling=skapa|String|vilken funktionstyp du vill ha|
|funktion=skapaKalendersida|String|vilken funktion du vill ha|
 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|anvandarId|int|användaren som äger Kalendersidan|
|KalenderId|int|Kalendern som sidan finns på|

 
#### skapaKalenderevent ####
_POST_: /api.php 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|tjanst=Kalender|String|tjänsten som du vill ha tag på är kalender|
|typ=funktion|String|Specifierar att du vill ha en funktion|
|handling=skapa|String|vilken funktionstyp du vill ha|
|funktion=skapaKalenderevent|String|vilken funktion du vill ha|
 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|anvandarId|int|användaren som äger eventet|
|KalenderId|int|Kalendersidan som eventet finns på|
|innehall|String|en beskrivning av eventet|
|titel|String|eventets namn|
|startTid|String|eventets startdatum, sekundexakt|
|slutTid|String|eventets slutdatum, sekundexakt|


#### bjudin ####
_POST_: /api.php 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|tjanst=Kalender|String|tjänsten som du vill ha tag på är kalender|
|typ=funktion|String|Specifierar att du vill ha en funktion|
|handling=skapa|String|vilken funktionstyp du vill ha|
|funktion=bjudin|String|vilken funktion du vill ha|
 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|eventID|int|eventet som du vill bjuda in någon till|
|KalenderIDS|array|kalendersidorna som du vill skicka inbjudan till|


## tabort ##

## redigera ##