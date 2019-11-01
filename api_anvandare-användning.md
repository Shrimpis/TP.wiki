api_anvandare.php har en funktion som heter getAnvandare. i parametern måste man skriva i databas variabeln **$conn**

den returnar anvandarId för en viss nyckel. 



**exempel:**

 if(isset($_POST['wiki'])){
               //anvandar id.
        wikiJson(getAnvandare($conn),$_POST['wiki'],$conn);
 }
