# Pas de paràmetres

Per interactuar amb el servidor el navegador (el client) pot passar paràmetres a traves de la *URL*.

`http://localhost/M07/pas_parametres.php?nombre=Ana`

On després de l'adreça web, iniciem amb un **?** una llista de paràmetres que es passen a l'script

```php
<?php

echo "Hola ". $_GET["nombre"]

?>
![](https://github.com/jvidal86/DAW.M7/blob/main/Captura%20de%20pantalla%202020-10-20%20a%20las%2014.35.34.png)


