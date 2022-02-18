# Manual de uso

1. solo necesita el servidor de apache que este encendido para poder que copile el `PHP`

2. en la carpeta test.php puede ver el ejemplo de como se usarían los métodos

***
3. si no entiende bien el anterior paso se explicara como se usa en este:
* lo primero que hay que hacer es alojar la libreria en la sona donde alla querido que esten todas las librerias a usar
* lo siguiente es llamar el archivo jsonPhp.php que esta en la libreria de JSONPhp se puede hacer de la siguiente forma:
> include('libs/JSONPhp/jsonPhp.php');

> include_once('libs/JSONPhp/jsonPhp.php');

> require('libs/JSONPhp/jsonPhp.php');

> require_once('libs/JSONPhp/jsonPhp.php');

* despues podemos hacer uso de el objeto de la siguiente manera:

si se quiere trabajar el archivo `.json` ya creado por la libreria 
> $json = new DbJson();
***












