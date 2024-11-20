## Estrategia de pruebas para creación de posts

| Identificador | Estrategia             | Descripción                                                                                               |
|---------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| EPO01_1       | Pool de datos a Priori | Crear un post con título y descripción para ser publicado más tarde                                                                |
| EPO01_2       | Pool pseudo aleatorio  | Crear un post con título y descripción para ser publicado más tarde                                                                |
| EPO01_3       | Aleatorio              | Crear un post con título y descripción para ser publicado más tarde                                                                |
| EPO02_1       | Pool de datos a Priori | Crear un post para ser publicado inmediatamente                                                           |
| EPO02_2       | Pool de datos a Priori | Crear un post para ser publicado inmediatamente                                                           |
| EPO03_1       | Pool de datos a Priori | Crear un post con imagen destacada adjunta                                                                |
| EPO04_1       | Pool de datos a Priori | Al crear un post sin escribir un título pero si cuerpo de post y se publica, se muestra (Untitled)        |


## Estrategia de pruebas para creación de pages

| Identificador | Estrategia             | Descripción                                                                                               |
|---------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| EPA01_1       | Pool de datos a Priori | Crear una página, darle al botón de preview y luego ser publicada                                         |
| EPA02_1       | Pool de datos a Priori | Crear una página con sólo título y texto en el cuerpo satisfactoriamente y publicarla                     |
| EPA03_1       | Pool de datos a Priori | Crear una página con una imagen adjunta                                                                   |
| EPA04_1       | Pool de datos a Priori | Crear una página con un audio adjunto                                                                     |
| EPA05_1       | Pool de datos a Priori | Crear una página con título, texto en el cuerpo y una URL customizada y publicarla                        |

## Estrategia de pruebas para creación de tags
| Identificador | Estrategia             | Descripción                                                                                               |
|---------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| ET01_1        | Pool de datos a Priori | Crear un tag modificando su slug con caracteres especiales                                                |
| ET02_1        | Pool de datos a Priori | Crear un tag con nombre existente                                                                         |
| ET03_1        | Pool de datos a Priori | Crear un tag con un nombre satisfactoriamente                                                             |
| ET04_1        | Pool de datos a Priori | Crear tag con metadata                                                                                    |

## Estrategia de pruebas para creación de members

| Identificador | Estrategia             | Descripción                                                                                               |
|---------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| EM01_1        | Pool de datos a Priori | Crear miembro con un correo válido se crea satisfactoriamente                                             |
| EM02_1        | Pool de datos a Priori | Crear miembro sin correo muestra un mensaje de error                                                      |
| EM03_1        | Pool de datos a Priori | La imagen del miembro debería tener las iniciales del primer y último nombre                              |
| EM04_1        | Pool de datos a Priori | Si el miembro tiene un sólo nombre la imagen debería tener una sola inicial                               |

## Estrategia de pruebas para creación de pages views

| Identificador | Estrategia             | Descripción                                                                                               |
|---------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| EPV01_1       | Pool de datos a Priori | Vista creada se despliega cuando se le asigna un nombre y se hace click en guardar                        |
| EPV02_1       | Pool de datos a Priori | Al intentar crear una vista sin un nombre se muestra un mensaje de error                                  |
| EPV03_1       | Pool de datos a Priori | Al presionar el botón "cancel" se cierra el modal de creación de vista                                    |
| EPV04_1       | Pool de datos a Priori | El botón de crear vista se muestra al seleccionar el filtro "public" dentro del desplegable "all access"  |