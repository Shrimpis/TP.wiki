### Innehållsförteckning
* [Introduktion](#introduktion)
* [De vanligaste svaren som kan uppstå](#de-vanligaste-svaren-som-kan-uppstå)
  - [200 (OK)](#201-ok)
  - [201 (Created)](#201-created)
  - [202 (Accepted)](#202-accepted)
  - [204 (No Content)](#204-no-content)
  - [400 (Bad Request)](#400-bad-request)


***


### Introduktion

Vi i utvecklingsteamet har valt att använda så kallade _HTTP response message_ för att informera användarna om deras begärans generella resultat. 

HTTP definierar fyrtio standardkoder som kan användas för att förmedla resultatet av en användares begäran. Statuskoderna är indelade i de fem kategorierna som presenteras nedan.

|Kategori   |Beskrivning   |
|-----------|--------------|
|1xx: Informativ|Kommunicerar information om överföringsprotokollnivå.|
|2xx: Framgång|Indikerar att användarens begäran accepterades framgångsrikt.|
|3xx: Omdirigering|Indikerar att användaren måste vidta några ytterligare åtgärder för att slutföra sin begäran.|
|4xx: Klientfel|Denna kategori av felstatuskoder riktar fingret mot klienter.|
|5xx: Serverfel|Servern tar ansvar för dessa felstatuskoder.|


### De vanligaste svaren som kan uppstå:

#### 200 (OK)
Denna indikerar att funktionen har framgångsrikt genomfört den åtgärd som klienten begärde, och att ingen mer specifik kod i 2xx-serien är lämplig.

#### 201 (Created)
Denna indikerar att funktionen har framgångsrikt genomfört den åtgärd som klienten begärde och genomfört någon typ av skapafunktion.

#### 202 (Accepted)
Denna indikerar att funktionen har framgångsrikt genomfört den åtgärd som klienten begärde och genomfört någon typ av redigerafunktion.

#### 204 (No Content)
Denna indikerar att funktionen har framgångsrikt genomfört den åtgärd som klienten begärde och genomfört någon typ av tabortfunktion.

#### 400 (Bad Request)
400 är den generiska felstatusen på klientsidan, används när ingen annan 4xx-felkod är lämplig. Fel kan vara som felformad begärsyntax, ogiltiga parametrar för förfrågningsmeddelanden eller för en vilseledande förfrågan.


