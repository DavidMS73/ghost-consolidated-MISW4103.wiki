## Introducción

Para la ejecución de las pruebas nos apoyamos de diversas librerías con el fin de obtener los datos necesarios. Entre ellas está Faker, la cual nos ayudaba a generar distintos datos como párrafos, nombres, sentencias, caracteres alfanuméricos, etc. que no mantenían ninguna relación entre ellos. También se hizo uso de Axios para realizar peticiones HTTP a Mockaroo y obtener data para los escenarios pseudo-aleatorios dinámicos.

## Aclaración del funcionamiento e integración
Antes de dar explicación a cada una de las estrategias, nos gustaría abordar el tema de la implementación para que no se generen confusiones y se entienda todo el proceso. 

En algunos casos encontrarás `Scenario`, los cuales corresponde a estrategia a priori, como se evidencia a continuación

<img src="https://github.com/user-attachments/assets/96ebc0c1-804e-4afa-85f9-92fe19a4f9c9" alt="drawing" width="600"/>

En otros diversos escenarios (mayoría), encontrarás que están definidos como `Scenario Outline` y en la parte inferior los `Examples`. Sin embargo, es de aclarar que estos examples no ponen explícitamente la variable definida en el ejemplo (es decir no son a-priori), sino que su finalidad es ejecutar una función según la estrategia. Para mayor claridad se presenta el siguiente caso de EPO01 - Create a post with title and description to be published later.

<img src="https://github.com/user-attachments/assets/2730aa3a-ba79-45d5-aac2-d34b9c6cfc90" alt="drawing" width="700"/>

### Caso a-priori

Se puede observar que el primer example es
```
| {a_priori(post-tuple1_title)}  | {a_priori(post-tuple1_description)}  |
```
En este caso, al llamarse el paso `I fill post title with "<title>"`

<img src="https://github.com/user-attachments/assets/839d2e30-db66-45dc-813e-b7201774482d" alt="drawing" width="500"/>

Se llama primero la función `dataProcessor`, en donde al darse cuenta que se le pasó  **(a_priori)**, como se ve en la siguiente imagen

<img src="https://github.com/user-attachments/assets/5c2cbf28-5e6d-4ab3-bd05-7d4671815b55" alt="drawing" width="500"/>

Se llaman los datos que están definidos en `scope.aPrioriDataPool` según el grupo definido, la tupla definida y el atributo dado. Para nuestro caso y step de ejemplo `{a_priori(post-tuple1_title)}`, se elegiría en el json `post.tuple1.title`, la cual corresponde a la imagen presentada a continuación. Es de aclarar que todos siguen el formato `a_priori([grupo]-[tupla]_[atributo])`.

<img src="https://github.com/user-attachments/assets/23bcd25a-3f00-4cf2-b4bb-151c7b30f132" alt="drawing" width="500"/>

Este mismo comportamiento se presentará para todos los examples que tengan `{a_priori(...)}`.

_**Cómo se cargó la data**_

La carga de esta información que viene del JSON (`a_priori.json`) está en el `hooks.js` en el `BeforeAll` como se ve en la siguiente imagen

<img src="https://github.com/user-attachments/assets/a787aa58-de41-431e-a69c-2d745f662a8d" alt="drawing" width="500"/>

### Caso pseudo-aleatorio dinámico

Se puede observar que el segundo example es
```
| {pseudo_aleatorio(post-title)} | {pseudo_aleatorio(post-description)} |
```
En este caso, al llamarse el paso `I fill post title with "<title>"` se llama también la función `dataProcessor`, pero en este caso entrará en otro if como se ve a continuación

<img src="https://github.com/user-attachments/assets/ddd76aa9-0257-4fd0-80d4-cbb877eca9a4" alt="drawing" width="500"/>

Se llaman los datos que están definidos en `scope.pseudoAleatorioDataPool` según el grupo definido, la posición definida y el atributo dado. Para nuestro caso y step de ejemplo `{pseudo_aleatorio(post-title)}`, se elegiría el grupo `post`, en la posición vendría lo que esté guardado en `scope.actualPseudoAleatorioPosition` (es una posición aleatoria del conjunto de datos que viene de Mockaroo que se guarda antes de iniciar el test para usar la data en cada test con el mismo objeto [se hará más profundidad en esto más adelante]), y el atributo correspondiente (en este caso title). La data que se obtiene de Mockaroo es como la siguiente imagen

<img src="https://github.com/user-attachments/assets/4e556fa5-5e5e-473e-8709-a630736cac0b" alt="drawing" width="700"/>

Este mismo comportamiento se presentará para todos los examples que tengan `{pseudo_aleatorio(...)}`.

_**Cómo se cargó la data**_

La carga de esta información viene directamente de Mockaroo, en el `hooks.js` en el `Before` se llama la función `pseudoAleatorioLoadInfoFromMockaroo()` como se ve en la siguiente imagen

<img src="https://github.com/user-attachments/assets/765362a8-e3b5-4b38-be8c-f2d0ee588235" alt="drawing" width="500"/>

Lo anterior permite que cada vez que se vaya a iniciar un test se ponga primero las posiciones en `undefined`, posteriormente se carga la información de Mockaroo y por último del conjunto de datos obtenido se elige una posición aleatoria que se mantendrá a lo largo del test para mantener la consistencia de los datos (estén relacionados entre ellos), como se ve en la siguiente imagen

<img src="https://github.com/user-attachments/assets/e9387f77-64fe-4f67-aad3-ae5226bb77ba" alt="drawing" width="600"/>

>‼️Disclaimer‼️
>
> Mockaroo presenta un límite de 200 llamados a la API en su forma gratuita, al dejarlo en el Before por los 120 escenarios se estaría llamando 480 veces Mockaroo generando que no se obtenga la información y por lo tanto, evitando que se pueda probar todos los tests satisfactoriamente. Para esto, habilitamos 2 opciones en el `properties.js`. La primera de ellas es `USE_API`, ponerla en `false` indicaría que no se llame Mockaroo sino que se cargue la información de un archivo llamado `pseudo_aleatorio.json` que tiene información descargada de una de las peticiones a Mockaroo (es muy claro en el equipo que tomarlo de este archivo sería a-priori sin embargo intentamos brindar el mayor número de herramientas posibles para que todos los escenarios se ejecuten). La segunda es `LOAD_PSEUDO_RANDOM_BEFORE_ALL`, el cual ponerla en `true` ejecuta la carga de datos desde Mockaroo una única vez al inicio de la ejecución de los test (`BeforeAll`), y no en el `Before` (antes de cada test), esto para que únicamente se hagan 4 llamados a la API cada vez que se corran todos los tests.

### Caso aleatorio

Se puede observar que el tercer example es
```
| {faker(alphanumeric)}          | {faker(paragraph)}                   |
```
En este caso, al llamarse el paso `I fill post title with "<title>"` se llama también la función `dataProcessor`, pero en este caso entrará en otro if como se ve a continuación

<img src="https://github.com/user-attachments/assets/ecdbfef5-fac8-44c6-bb36-fdd048acedf0" alt="drawing" width="400"/>

<img src="https://github.com/user-attachments/assets/bcac8338-44c8-4b17-8529-793d936d1f7f" alt="drawing" width="600"/>

Los datos se dan según el tipo de dato requerido. Para nuestro caso y step de ejemplo `{faker(alphanumeric)}`, se elegiría de faker un string alfanumérico. En caso de que se le pasara `faker(internal_alphanumeric)` se pondría un # al inicio.

Este mismo comportamiento se presentará para todos los examples que tengan `{faker(...)}`.

_**Cómo se cargó la data**_

La carga de esta información viene directamente de Faker, cada vez que se llame la función se hace un `faker.seed()` para obtener una semilla aleatoria.

## Estrategias Pool de Datos

### Pool de datos a priori
La estrategia de pool de datos a priori se basa en usar un conjunto de datos ya predefinido y conocido para los escenarios. En nuestro proyecto de pruebas esta estrategia se implementa usando datos específicos que se encuentran en el archivo `a_priori.json` (ghost-consolidated-MISW4103/DataValidation/Puppeteer-Cucumber/data_pools/a_priori.json). En este archivo se encuentran datos específicos y controlados para los escenarios que se usan para validar diversas funcionalidades del sistema de manera predecible. También, en algunos casos encontrarás estos datos directamente quemados en el Scenario.

### Pool de datos (pseudo) aleatorio dinámico
La estrategia de pool de datos pseudo-aleatorio dinámico se basa en crear un conjunto de datos pseudo-aleatorio que tienen una relación entre sí, e.g. un nombre, apellido y correo que al generarlos existe una relación entre los 3 (Andres, Donoso, andres.donoso@correo.com). En nuestro proyecto, creamos unos esquemas en Mockaroo que contienen la estructura de los objetos utilizados en los escenarios (e.g. Post, Tag, User, etc.). Luego hacemos una conexión al API de Mockaroo para poder generar los datos y utilizarlos en los escenarios que utilicen esta estrategia.
Algunos de los esquemas configurados son:

<img src="https://github.com/user-attachments/assets/045ac947-6f2a-4d92-b5a5-1c3660c50026" alt="drawing" width="600"/>


<img src="https://github.com/user-attachments/assets/3978aa96-857d-48db-822c-3a513d1d386f" alt="drawing" width="900"/>

Y las APIs creadas son:

<img src="https://github.com/user-attachments/assets/616d3462-8a97-4eba-9dbc-b21ed57fd8af" alt="drawing" width="600"/>

### Aleatorio
La estrategia aleatoria se basa en generar datos que no tienen ninguna relación entre sí (e.g. Nombre: Andres, País: Colombia, Ciudad: París). En nuestra implementación utilizamos faker para la aplicación de esta estrategia.