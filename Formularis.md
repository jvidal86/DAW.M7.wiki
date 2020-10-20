# Formularis

Els formularis son una de les eines bàsiques per a enviar informació al servidor i que aquest les processi i en retorni una resposta adequada.

El següents dos codis mostren la integració del formulari HTML i el codi executat en el servidor que en mostrarà els resultats.

```html
<form action="login_basic.php" method="POST">
    <input name="usuari" type="text"/><br/>
    <input name="clau" type="password"/><br/>
    <input type="submit" value="submit"/><br/>
</form>
```

```php
<?php
 echo 'Usuari ha introduït: '. $_POST['usuari']. '<br/>';
 echo 'Clau introduïda :'. $_POST['clau']. '<br/>';
?>
```
