Tar in variablerna $tjanst, $anamn och $password. 
Sätt $tjanst som en hidden hårdkodad till den tjänst ni använder.
$anamn och $password är inmatning för ett inloggningssystem.


Om inloggning lyckas och $tjanst är satt som 'blogg' returnas en Json array med användarnamnet, lösenordet och bloggid på den bloggen användaren äger. Om $tjanst är 'wiki' eller 'kalender' returnas användarnamnet, lösenordet, och rollen användaren har på kalendern/wikin.