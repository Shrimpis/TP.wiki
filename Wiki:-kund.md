## Introduktion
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
Döljer en wiki. Om wikin redan är dold så blir wikin synlig igen.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|wikiId|int|id på wikin som man vill dölja.

#### doljWikiSida
Döljer en wikisida. Om wikisidan redan är dold så blir den synlig igen.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|id|int|id på wikisidan som ska döljas|

#### godkannUppdatering
Godkänner en uppdatering som finns i wikiuppdaterings tabellen på databasen och lägger in den uppdateringen i wikisidor.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|uppdateringId|int|id på den uppdatering som ska godkännas|
|sidId|int|id på den wikisidan som uppdateringen ska läggas på|
|godkantAv|int|id på användaren som godkände uppdateringen|

#### nekaUppdatering
Nekar en uppdatering från wikiuppdaterings tabellen i databasen och lägger in den uppdateringen i nekadwikiuppdaterings tabellen.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|id|int|id på uppdateringens id som ska bli nekad|
|nekadAv|int|id på användaren som neka uppdateringen|

#### lasaWikiSida
Låser en wikisida så att ingen kan göra en ny uppdatering på den.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|id|int|id på den wikisidan som ska låsas|

#### privatiseraWiki
Gör en wiki privat så att bara valda personer får se wikin.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|wikiId|int|id på den wikin som ska bli privat|
|privat|int|Om satt till 0 är wikin öppen, om satt till 1 är wikin privat|

## Ta bort

#### tabortWiki
Tar bort en wiki och alla relaterade objekt på den.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|wikiId|int|id på wikin som ska tas bort|

#### tabortWikiSida
Tar bort en wikisida och alla relaterade objekt på den.

Variabler:

| Variabler | Typ | Beskrivning |
|-----------|------------------|--------------|
|sidId|int|id på sida som ska tas bort|








