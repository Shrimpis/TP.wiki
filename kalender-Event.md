
# Hämta
Skickar man 0 argument så kommer den att retunera alla Event som är kopplade till den inloggade kalendern. Detta kommer att retuneras i JSON format

Code : INT : Status siffra,
status: String : Status,
msg : String : Status meddelande,
title : String : Event Titel,
namn : String : namnet på den som gjorde eventet,
start : String : starttid,
slut : String sluttid
ID : int : kalenderID

Skickar man med två argument kommer den att att ändra från väntande till antingen accepterad eller nekad.

Status : int : 1 = acceptera, 2 = Neka
kalenderID : int : berättar vilket kalenderevent id som det är kopplat till


