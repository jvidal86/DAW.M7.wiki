# Pas de paràmetres

Per interactuar amb el servidor el navegador (el client) pot passar paràmetres a traves de la *URL*.

`http://localhost/M07/pas_parametres.php?nombre=Ana`

On després de l'adreça web, iniciem amb un **?** una llista de paràmetres que es passen a l'script

```php
<?php

echo "Hola ". $_GET["nombre"]

?>
![](Captura de pantalla 2020-10-20 a las 14.35.34.png)


