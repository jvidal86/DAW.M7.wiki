# Mostrar Variables

## Variables

PHP es un llenguatge no tipat, per tant en declarar variables no s'especifica el seu tipus. L'interpret de PHP determina i converteix automàticament el tipus de dades per a la instrucció determinada.

```php
$variable;
$enter = -10;
$decimal = 3.14;
$text = 'Benvingut';
```

Tot i això els tipus intrinsic també es poden convertir explicitament utiltizant l'operador de *cast* `(...)`.

|Tipus  | Cast   |
|-------|--------|
|Integer| (int) |
|Float  | (float) |
|String | (string)|
|Boolean| (bool) |
|array  | (array)|


## Mostrar Variables

Hi ha diverses maneres de mostrar variables en PHP. LA diferencència principal amb llenguatges com Java o C és que les variables poden estar integrades dins d'una cadena de text. Aquesta característica es deguda al processament especial de cadenes amb doble `"`.

* Mostrar només el valor

```php
$cadena = 'Hola';
$enter = -3000;
$resposta = true;

echo $cadena;
echo $enter;
echo $resposta;
```

* Mostrar valor dins d'un missatge de text

```php
$valor = 15;

echo "El valor introduït és: $valor \n";
```

## Convertir Variables

En cas que sigui necessari forçar una conversió de tipus d'una variable, s'utiltiza l'operador de cast davant de la variable.

```php
$valor = 123;

$float = (float) $valor;

var_dump($valor);
var_dump($float);
```