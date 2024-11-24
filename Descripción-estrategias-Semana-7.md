## Introducción

Para la ejecución de las pruebas nos apoyamos de diversas librerías con el fin de obtener los datos necesarios. Entre ellas está Faker, la cual nos ayudaba a generar distintos datos como párrafos, nombres, sentencias, caracteres alfanuméricos, etc. que no mantenían ninguna relación entre ellos. También se hizo uso de Axios para realizar peticiones HTTP a Mockaroo y obtener data para los escenarios pseudo-aleatorios dinámicos.

## Estrategias Pool de Datos

### Pool de datos a priori
La estrategia de pool de datos a priori se basa en usar un conjunto de datos ya predefinido y conocido para los escenarios. En nuestro proyecto de pruebas esta estrategia se implementa usando datos específicos que se encuentran en el archivo `a_priori.json` (ghost-consolidated-MISW4103/DataValidation/Puppeteer-Cucumber/data_pools/a_priori.json). En este archivo se encuentran datos específicos y controlados para los escenarios que se usan para validar diversas funcionalidades del sistema de manera predecible.

### Pool de datos (pseudo) aleatorio dinámico

### Aleatorio