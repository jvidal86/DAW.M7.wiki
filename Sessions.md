# _SESSIONS

```php
<?php
session_start();
if ( !isset($_COOKIE['visites'])) {
    setcookie('visites', '1', time() + 3600 *  24);
    echo "Benvingut per primer cop!";
} else {
    $nVisites = $_COOKIE['visites'];
    $nVisites++;

    setcookie('visites', $nVisites, time() + 3600 * 24);
    echo "Benvingut per $nVisites vegades";
}

if ( !isset($_SESSION['comptador'])) {
    $_SESSION['comptador'] = 0;
} else {
    $_SESSION['comptador']++;
}

echo "Hola sessio ".$_SESSION['comptador'];
echo "<br/> <a href ='sessio_us_basic2.php'> Següent </a>";
?>
```