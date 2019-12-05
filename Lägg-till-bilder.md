För att kunna lägga till bilder på sidan måste du ha något som skickar det som $_FILES["file"] 

Detta kan du gör genom att antingen göra en form med inputs t. ex

```html
<form method="post" enctype="multipart/form-data" action="funktioner/skapaBilder.php">
    <input type="file" name="file">
</form>
```

bara JPG, PNG, GIF och JPEG är godkända bild typer som tjänsten godtar

Max bild storlek är 500 000 kilobyte

Man kommer att få tillbaka en json sträng med ett svar. Den är uppdelade i två kategorier första är "status" som förklarar om det blev "succes" vilket betyder att bilden laddes eller "Failure" vilket betyder att något gick fel i uppladningen. Den andra kategorin är "resp" vilket står för "response" denna kommer vid "success" ge dig en fil sökväg till bilden på servern, eller vid "Failure" berätta vad felet är för något