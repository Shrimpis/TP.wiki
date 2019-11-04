### Introduktion

I vår webbtjänst för blogg finns flera funktioner som delas in i tre kategorier: Skapa, redigera och Ta bort. Dessa funktioner är hur du interagerar med våran tjänst för blogg och nedan ser du vad de behöver för att fungera.

### Skapa

_skapaBlogg:_

| Variabel | Typ | Beskrivning |
|---------|---|-------------|
| anvandarId | int | Bestämmer vilken användare som skapade bloggen |
| titel | varchar | Titeln på bloggen som skapas |

_skapaInlagg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| bloggId | int | Bestämmer vilken blogg som inlägget ska läggas in på |
| title | varchar | Sätter titeln på inlägget |
| innehall | text | Sätter innehållet på inlägget |

_skapaKommentar:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| anvandarId | int | Bestämmer vilken användare som gjorde kommentaren |
| inlaggsId | int | Bestämmer vilket inlägg som kommentaren är på |
| text | varchar | Sätter innehållet på kommentaren |
| hierarchyID | int | Bestämmer om kommentaren är en kommentar på en annan kommentar och vilken |

_flaggaBlogg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| bloggid | int | Bestämmer vilken blogg som ska flaggas |
| anvandarID | int | Bestämmer vilken användare som gjorde flaggningen |

_flaggaKommentar:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| kommentarid | int | Bestämmer vilken kommentar som ska flaggas |
| anvandarID | int | Bestämmer vilken användare som gjorde flaggningen |

_gillaInlagg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| inlaggsId | int | Bestämmer vilket inlägg som ska gillas |
| anvandarId | int | Bestämmer vilken användare som gillade inlägget |

### Redigera

_redigeraBlogg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| bloggId | int | Bestämmer vilken blogg som ska ändras |
| Titel | varchar | Sätter vad titeln ska ändras till |

_redigeraInlagg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| inlaggId | int | Bestämmer vilket inlägg som ska ändras |
| Titel | varchar | Sätter vad titeln ska ändras till |
| innehall | text | Sätter vad innehållet ska ändras till |

_redigeraKommentar:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| kommentarId | int | Bestämmer vilken kommentar som ska ändras |
| text | text | Sätter vad texten på kommentaren ska ändras till |

_privatiseraBlogg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| bloggId | int | Bestämmer vilken blogg som ska privatiseras |
| privat | tinyInt | Sätter bloggen till privat eller inte privat |

_censureraKommentar:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| id | int | Bestämmer vilken kommentar som ska censureras |

### Ta bort

_tabortBlogg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| bloggId | int | Bestämmer vilken blogg som ska tas bort |

_tabortInlagg:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| inlaggsId | int | Bestämmer vilket inlägg som ska tas bort |

_tabortKommentar:_

| Variabler | Typ | Beskrivning |
|-----------|-----|-------------|
| kommentarId | int | Bestämmer vilken kommentar som ska tas bort |


