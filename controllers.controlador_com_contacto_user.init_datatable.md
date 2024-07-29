## init_datatable

La función init_datatable inicializa y configura las columnas y filtros que se utilizarán en un datatable. Esto se hace creando y devolviendo un objeto de tipo stdClass que contiene dos propiedades principales: columns y filtro.

### Signatura

```php
public function init_datatable(): stdClass
```
### Parámetros



### Retorna
- **stdClass** Un objeto que contiene la configuración del datatable.
     *         - columns: Un array asociativo donde las claves representan el
     *           identificador de cada columna y los valores son arrays asociativos
     *           con los títulos de las columnas.
     *         - filtro: Un array que contiene los campos que se utilizarán para
     *           filtrar los datos en el datatable.


### Explicación Detallada

* Crear un objeto de tipo stdClass llamado $datatables.
* Configurar las columnas del datatable, asignando títulos a cada columna.
* Configurar los campos que se usarán para filtrar los datos en el datatable.
* Retornar el objeto configurado.


### Ejemplos
```php
$datatableConfig = $this->init_datatable();
print_r($datatableConfig->columns);
print_r($datatableConfig->filtro);

```

### Código de la Función
```php
public function init_datatable(): stdClass
    {
        $datatables = new stdClass();
        $datatables->columns = array();
        $datatables->columns['com_contacto_user_id']['titulo'] = 'Id';
        $datatables->columns['com_contacto_nombre']['titulo'] = 'Contacto';
        $datatables->columns['com_contacto_ap']['titulo'] = 'AP';
        $datatables->columns['com_contacto_am']['titulo'] = 'AM';
        $datatables->columns['com_contacto_correo']['titulo'] = 'Correo';
        $datatables->columns['com_cliente_razon_social']['titulo'] = 'Cliente';
        $datatables->columns['adm_usuario_user']['titulo'] = 'User ';
        $datatables->columns['adm_grupo_descripcion']['titulo'] = 'Grupo ';

        $datatables->filtro = array();
        $datatables->filtro[] = 'com_contacto_user.id';
        $datatables->filtro[] = 'com_contacto.nombre';
        $datatables->filtro[] = 'com_contacto.ap';
        $datatables->filtro[] = 'com_contacto.am';
        $datatables->filtro[] = 'com_contacto.correo';
        $datatables->filtro[] = 'com_cliente.razon_social';
        $datatables->filtro[] = 'adm_usuario.user';
        $datatables->filtro[] = 'adm_grupo.descripcion';

        return $datatables;
    }
```