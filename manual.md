# Manual de uso

1. Solo necesita el servidor de apache que este encendido para poder que compile el `PHP`

2. En la carpeta test.php puede ver el ejemplo de como se usarían los métodos

***
3. Si no entiende bien el anterior paso se explicara como se usa en este:
* Lo primero que hay que hacer es alojar la librería en la zona donde haya querido que estén todas las librerías a usar
* Lo siguiente es llamar el archivo jsonPhp.php que está en la librería de JSONPhp se puede hacer de la siguiente forma:
> include('libs/JSONPhp/jsonPhp.php');

> include_once('libs/JSONPhp/jsonPhp.php');

> require('libs/JSONPhp/jsonPhp.php');

> require_once('libs/JSONPhp/jsonPhp.php');

* Después podemos hacer uso del objeto de la siguiente manera:

Si se quiere trabajar el archivo `.json` ya creado por la librería 
> $json = new DbJson();

Si quiere trabajar con una nueva base de datos `.json` en su ruta deseada

Recuerda no colocar la extensión del formato, ya que la librería lo hace
> $json = new DbJson(rutaDeseada/miNuevaDB);

Una vez instanciado el objeto podemos hacer uso de sus metodos:
> CreateOnlyTables(array())

> CreateFieldsTable('NombreTabla', array())

> UpdateFieldsTableId(id, 'NombreTabla', array())

> DeleteFieldsTableId(id)

> All() ó All('NombreTabla')

> GetTableId(id, 'NombreTabla')

> GetTableField('campo', 'valor', 'NombreTabla') ó GetTableField('campo', 'valor', 'NombreTabla', 'condicion')
***


# Uso de los metodos 












