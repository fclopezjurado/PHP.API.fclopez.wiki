# PHP.API.fclopez
Wiki de documentación de la práctica de MIW _PHP. ECP1. Desarrollo de una API REST_

## Instalación
La carpeta raíz _PHP.API.fclopez_ con todo el código fuente, debe ser alojada en la carpeta raíz del servidor.

Toda la implementación ha sido realizada, siguiendo esta estructura de directorios.

## Cliente Web Swagger y Definición de la API REST
Se ha hecho uso del cliente swagger que se encuentra en [/public/api-docs](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/public/api-docs).

La definición de la API REST se ha realizado en formato JSON y se encuentra en el fichero [swagger.json](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/public/api-docs/models/swagger.json).

En el fichero [index.html](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/public/api-docs/index.html) también se han realizado ajustes, para que el cliente web swagger pueda cargar correctamente el fichero [swagger.json](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/public/api-docs/models/swagger.json), con la definición de la API REST

## Implementación de la API REST
Las clases que representan a las entidades definidas en la BBDD se encuentran en la carpeta [models](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/src/models). Se han realizado ajustes y ampliaciones, para poder desarrollar las funcionalidades de la API.

Los controladores que gestionan estas entidades e implementan la lógica de la persistencia, manejar el componente [Doctrine](http://www.doctrine-project.org/) de [Symfony](http://symfony.es/). Se encuentran en la carpeta [controllers](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/src/controllers)

Para la definición de las rutas, se han implementado unos proveedores de rutas. Estas rutas se han definido en dos proveedores, en función de la entidad involucrada. Las rutas relacionadas con la entidad [User](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/models/User.php) se encuentran en [UserRoutesProvider](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/routes/UserRoutesProvider.php). Las rutas relacionadas con la entidad [Result](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/models/Result.php) se encuentran en [ResultRoutesProvider](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/routes/ResultRoutesProvider.php).

Tambien el comportamiento de la ruta raiz _/_ que debe de redirigir al [Cliente Web Swagger](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/public/api-docs), se encuentra definido en el proveedor de rutas [MainRoutesProvider](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/routes/MainRoutesProvider.php)

El resto de ficheros que se encuentran en [src](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/src) podrían haber sido alojados en [config](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/src/config). No ha sido así, por preservar su ubicación respecto a la versión inicial del producto.

## Logs del sistema
Los logs se que generan en la utilización del [Cliente Web Swagger](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/public/api-docs) o peticiones realizadas a través del cualquier cliente REST, se almacenan en [/logs/app.log](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/logs/app.log). Los generados por las pruebas unitarias con [PHPUnit](https://phpunit.de/) alojadas en [/tests](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/tests), se almacenan en [/tests/logs/app.log](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/tests/logs/app.log).

## Pruebas unitarias de entidades
Las pruebas unitarias de las entidades [User](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/models/User.php) y [Result](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/models/Result.php) implementadas con [PHPUnit](https://phpunit.de/), se encuentran almacenadas respectivamente en [UserTest](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/tests/models/UserTest.php) y [ResultTest](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/tests/models/ResultTest.php)

## Pruebas funcionales de la API REST
Las pruebas funcionales de la API REST, se encuentran divididas en dos clases. La clase [UserRoutesProviderTest](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/tests/routes/UserRoutesProviderTest.php) valida todas las rutas definidas para gestionar la entidad [User](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/models/User.php). La clase [ResultRoutesProviderTest](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/tests/routes/ResultRoutesProviderTest.php) valida todas las rutas definidas para gestionar la entidad [Result](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/src/models/Result.php).

Tambien el comportamiento de la ruta raiz _/_ que debe de redirigir al [Cliente Web Swagger](https://github.com/fclopezjurado/PHP.API.fclopez/tree/master/public/api-docs), se valida con la prueba funcional implementada en la clase[MainRoutesProviderTest](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/tests/routes/MainRoutesProviderTest.php)

A mencionar, todas las pruebas funcionales realizadas, se apoyan en otra prueba funcional que simula el comportamiento de una petición y su correspondiente respuesta. Esta funcionalidad se encuentra implementada en la clase [RunAppTest](https://github.com/fclopezjurado/PHP.API.fclopez/blob/master/tests/routes/RunAppTest.php)

#### NOTA: Todas las pruebas funcionales, necesitan que todas las tablas de la BBDD se encuentren vacías y sus índices autoincrementales sin inicializar, para su correcto funcionamiento. ####