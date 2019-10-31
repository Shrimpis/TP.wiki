# hur man använder Kalendertjänster #
## Skapa ##

#### skapaKalender ####
_POST_: /api.php 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|anvandarId|int|användaren som äger Kalendern|
|titel|String|titel på Kalendern|
 
|Variabler|Typ|Beskrivning|
|---------|------|--------|
|tjanst=Kalender|String|tjänsten som du vill ha tag på är kalender|
|typ=funktion|String|Specifierar att du vill ha en funktion|
|handling=skapa|String|vilken funktionstyp du vill ha|
|funktion=skapaKalender|String|vilken funktion du vill ha|
 
#### skapaKalendersida ####
_POST_: /api.php 

|Variabler|Typ|Beskrivning|
|---------|------|--------|
|anvandarId|int|användaren som äger Kalendersidan|
|KalenderId|int|Kalendern som sidan finns på|

 
|Variabler|Typ|Beskrivning|
|---------|------|--------|
|tjanst=Kalender|String|tjänsten som du vill ha tag på är kalender|
|typ=funktion|String|Specifierar att du vill ha en funktion|
|handling=skapa|String|vilken funktionstyp du vill ha|
|funktion=skapaKalendersida|String|vilken funktion du vill ha|