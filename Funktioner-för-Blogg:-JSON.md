# Json:
### post användning:


Om inget är set så vissas alla bloggar för användaren som ägger nyckeln.
innehåller information om användaren och en array som heter **bloggar**. denna array visar endast **id**, om den är **privat** och **titel** på bloggen.


**blogg** är set så visas titeln och alla inlägg.
innehåller information på användaren och bloggen som är vald. den har även en array som **heterblogginlagg** har ett **datum**, **id** och **titel**


Om **blogg** och **inlagg** är set så visas allt i det inlägget.
det finns **datum** en array som heter **gillningar** ett **id**, **innehall** en array som heter **kommentarer**
komentarer innehåller en array av kommentarer. deta är rekursivt vilket betyder att det kan finnas kommentarer i kommentarer oändligt. i varje kommentar så finns det 
