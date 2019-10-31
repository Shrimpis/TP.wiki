##Introduktion
Alla wiki funktioner använder sig utav POST för att skicka information. För att få en förståelse för vilken funktion som anropas, var god och se [Funktioner för API](https://github.com/Shrimpis/TP/wiki/Funktioner-f%C3%B6r-API).


## Skapa

#### skapaWiki
Skapa en wiki.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|anvandarId|int|id på användaren som skapar wikin|
|titel|varchar|Titeln på den nya wikin|

#### skapaWikiUppdatering
Skapa en wikiuppdatering.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|wikiId|int|id på wikin som man vill lägga sidan på|
|sidId|int|id på wikisidan som ska bli uppdaterad, om id är noll skapas en ny sida|
|bidragsgivare|int|id på användaren som skrev uppdateringen|
|titel|varchar|Titeln på wikisidan|
|innehall|text|Innehållet i inlägget, kan vara text eller bild|


#### sokFalt
Söker efter ett objekt.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|sok|varchar|Värdet på vad som söks efter|

## Redigera

#### doljWiki
Döljer en wiki. Om wikin redan är dold så blir wikin 

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|wikiId|int|id på wikin som man vill dölja.









