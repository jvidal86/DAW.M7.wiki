# Pas de paràmetres

Per interactuar amb el servidor el navegador (el client) pot passar paràmetres a traves de la *URL*.

`http://localhost/M07/pas_parametres.php?nombre=Ana`

On després de l'adreça web, iniciem amb un **?** una llista de paràmetres que es passen a l'script

```php
<?php

echo "Hola ". $_GET["nombre"]

?>
```

![](https://github.com/jvidal86/DAW.M7/blob/main/Captura%20de%20pantalla%202020-10-20%20a%20las%2014.35.34.png)

Anàlisis del codi:

**$_GET** es una variable interna, un array, que emmagatzema informació sobre el *request* que fa el navegador.

El paràmetre s'accedeix no pel seu índex però pel seu nom, en aquest cas "nombre".

## Comprovar paràmetres

* empty()
* is_null()


```php
<?php
if( empty($_GET["nombre"])) {
    echo "Error: no hi ha el nom";
} else {
    echo "Correcte: Hola ". $_GET["nombre"]
}
?>
```


## Activitats

1. Escriu un arxiu que rebi dos paràmetres, num1 i num2, i mostri la seva suma.  S'ha de realitzar una programació segura i per tant cal comprovar el paràmetres i que no causin error.

2. Escriu un arxiu que rebi dos paràmetres, numerador i divisor, i en mostri la seva divisió. S'ha de realitzar una programació segura i per tant cal comprovar el paràmetres i que no causin error.


