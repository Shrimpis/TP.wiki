### Innehållsförteckning
* [Introduktion](#introduktion)
* [De vanligaste svaren som kan uppstå](#de-vanligaste-svaren-som-kan-uppstå)
  - [200 (OK)](#201-ok)
  - [201 (Created)](#201-created)
  - [202 (Accepted)](#202-accepted)
  - [204 (No Content)](#204-no-content)
  - [301 (Move Permanently)](#301-move-permanently)
  - [400 (Bad Request)](#400-bad-request)
  - [401 (Unauthorized)](#401-unauthorized)
  - [404 (Not Found)](#404-not-found)
  - [415 (Unsupported Media Type)](#415-unsupported-media-type)


***


### Introduktion

Vi i utvecklingsteamet har valt att använda så kallade _HTTP response message_ för att informera användarna om deras begärans generella resultat. 

HTTP definierar fyrtio standardkoder som kan användas för att förmedla resultatet av en användares begäran. Statuskoderna är indelade i de fem kategorierna som presenteras nedan.

|Kategori   |Beskrivning   |
|-----------|--------------|
|1xx: Informativ|Kommunicerar information om överföringsprotokollnivå.|
|2xx: Framgång|Indikerar att användarens begäran accepterades framgångsrikt.|
|3xx: Omdirigering|Indikerar att användaren måste vidta några ytterligare åtgärder för att slutföra sin begäran.|
|4xx: Klientfel|Denna kategori av felstatuskoder pekar mot klienterna.|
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

#### 301 (Move Permanently)
Den här svarskoden innebär att URI för den begärda resursen har ändrats. Förmodligen skulle den nya URI ges i svaret.

#### 400 (Bad Request)
400 är den generiska felstatusen på klientsidan, används när ingen annan 4xx-felkod är lämplig. Fel kan vara som felformad begärsyntax, ogiltiga parametrar för förfrågningsmeddelanden eller för en vilseledande förfrågan.

#### 401 (Unauthorized)
Även om HTTP-standarden anger "Unauthorized" betyder detta svar också "unauthenticated". Det vill säga att klienten måste verifiera sig själv för att få det begärda svaret.

#### 404 (Not Found)
Servern kan inte hitta den begärda resursen. I webbläsaren betyder det att webbadressen inte känns igen. I ett API kan detta också betyda att slutpunkten är giltig men resursen i sig inte existerar. Servrar kan också skicka detta svar istället för 403 för att dölja förekomsten av en resurs från en obehörig klient. Den här svarskoden är förmodligen den mest kända på grund av dess ofta förekommande webben.

#### 415 (Unsupported Media Type)
Medieformatet för den begärda informationen stöds inte av servern, så servern avvisar begäran.



