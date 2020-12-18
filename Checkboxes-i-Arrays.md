# Utilitzar Checkboxes i Arrays

Utilitzant el codi següent com a plantilla, el formulari enviara un array de arrays amb els checkboxes seleccionats.

* Per agrupar checkboxes i crear un array (conjunt) utilitzar l'atribut name com `name="M01[]`

```html
<form action="ctr_checkboxes.php" method="POST">
    <input type="checkbox" name="M01[]" value="M01-UF1" id="M01-UF1"/>
    <label for="M01-UF1"> M01-UF1</label><br/>
    <input type="checkbox" name="M01[]" value="M01-UF2" id="M01-UF2"/>
    <label for="M01-UF2"> M01-UF2</label><br/>
    
    <input type="checkbox" name="M02[]" value="M02-UF3" id="M01-UF3"/>
    <label for="M01-UF3"> M02-UF3</label><br/>
    <input type="checkbox" name="M02[]" value="M02-UF4" id="M01-UF4"/>
    <label for="M01-UF4"> M02-UF4</label><br/>
    <input type="checkbox" name="M02[]" value="M02-UF5" id="M01-UF5"/>
    <label for="M01-UF5">M02-UF5</label><br/>

    <input type="submit"/>
</form>
```

El PHP que processarà l'acció, i que de moment només visualitzarà el contingut de `$_POST`.

```php
<?php
print_r($_POST)
?>
```

Si executes el següent codi, observaràs que a la variable `$_POST` només hi ha els valors dels checkboxes que han estat seleccionats.

El següent fragment mostra un exemple d'haver seleccionat 3 checkboxes:

```txt
Array ( [M01] => Array ( [0] => M01-UF2 ) [M02] => Array ( [0] => M02-UF4 [1] => M02-UF5 ) )
```
