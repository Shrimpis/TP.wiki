# Json:
### URL användning:
**antal** är inte klar.

**anvandare**=”nummer” & **blogg**=”nummer” & **inlagg**=”nummer” **antal**=”nummer”.
 om inget är valt så visas alla användare. denna json innehåller **anamn**, **email **och **id**


Om endast **anvandare** är set så vissas alla bloggar för den användaren.
innehåller information om användaren och en array som heter **bloggar**. denna array visar endast **id**, om den är **privat** och **titel** på bloggen.


Om **anvandare** och **blogg** är set så visas titeln och alla inlägg.
innehåller information på användaren och bloggen som är vald. den har även en array som **heterblogginlagg** har ett **datum**, **id** och **titel**


Om **anvandare**, **blogg** och **inlagg** är set så visas allt i det inlägget.
det finns **datum** en array som heter **gillningar** ett **id**, **innehall** en array som heter **kommentarer**
komentarer innehåller en array av kommentarer. deta är rekursivt vilket betyder att det kan finnas kommentarer i kommentarer för evigt. i varje kommentar så finns det 
