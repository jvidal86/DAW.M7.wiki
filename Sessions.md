# _SESSIONS


```php
<?php
session_start();

if ( !isset($_SESSION['comptador'])) {
    $_SESSION['comptador'] = 0;
} else {
    $_SESSION['comptador']++;
}

echo "Hola sessio ".$_SESSION['comptador'];
?>
```

## Recursos
* [w3schools](https://www.w3schools.com/php/php_sessions.asp)