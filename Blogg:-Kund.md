### Introduktion

I vår webbtjänst för blogg finns flera funktioner som delas in i tre kategorier: Skapa, redigera och Ta bort.

### Förfrågning

När man gör en förfrågning mot våran bloggtjänst så krävs det att man skickar med fem variabler:

| Variabel | Typ/Input | Beskrivning |
|----------|-----|-------------|
|nyckel|varchar|API-nyckeln som verifierar att användaren har tillgång till tjänsten|
|tjanst|blogg/wiki/kalender|Vilken tjänst som ska kallas och användas|
|typ|function/json|Väljer om du antingen vill kalla en funktion eller visa upp information från en JSON|
|handling|skapa/redigera/tabort|Väljer vilken typ av funktion som ska kallas|


### Skapa

_SkapaBlogg:_

| Variabel | Typ | Beskrivning |
|---------|---|-------------|
|anvandarId|int|Är ID för vilken avändare som skapar bloggen|
|titel|varchar|Titeln på bloggen som skapas|

