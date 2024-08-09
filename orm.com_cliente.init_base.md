## init_base

La función init_base realiza una inicialización básica de un array de datos. Su propósito principal es verificar si el array contiene una clave razon_social y, si la clave descripcion no está presente, asignar el valor de razon_social a descripcion. Esta función es útil para asegurar que el array tenga una estructura consistente, especialmente en contextos donde la descripción es opcional pero debería heredar el valor de razon_social si no está definida.


### Signatura

```php
final protected function init_base(array $data): array
```
### Parámetros
* $data -(array): Un array asociativo que contiene datos, donde la función verificará y potencialmente añadirá la clave descripcion basada en el valor de razon_social.


### Retorna
- **array** Retorna el array $data modificado, en el cual se asegura que, si existe razon_social y no existe descripcion, entonces descripcion se iguala al valor de razon_social.



### Explicación Detallada

* Verificación de Claves razon_social y descripcion:
* * La función primero verifica si el array $data contiene una clave llamada razon_social y si no tiene una clave descripcion.
* * Si ambas condiciones se cumplen, se asigna el valor de razon_social a descripcion.

* Retorno del Array Modificado:
* * La función retorna el array $data, que puede haber sido modificado si se cumplieron las condiciones anteriores.



### Ejemplos
```php
$data = [
    'razon_social' => 'Compañía XYZ',
    // 'descripcion' no está definida
];

$data_modificado = $this->init_base($data);

print_r($data_modificado);
// Resultado esperado:
// Array
// (
//     [razon_social] => Compañía XYZ
//     [descripcion] => Compañía XYZ
// )

```

### Código de la Función
```php
final protected function init_base(array $data): array
    {
        if (isset($data['razon_social']) && !isset($data['descripcion'])) {
            $data['descripcion'] = $data['razon_social'];
        }

        return $data;
    }
```