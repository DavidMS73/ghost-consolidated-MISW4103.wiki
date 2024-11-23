Los escenarios se encuentran el siguiente archivo: [Escenarios Ghost - Semana 7](https://docs.google.com/spreadsheets/d/1AFROSoq_T1n5AiUdBT74QbDFyd_VPfsxFsHIyjm8p0M/edit?usp=sharing)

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
| EPA01_2       | Pool de datos pseudo aleatorio dinámico | Crear una página, darle al botón de preview y luego ser publicada                        |
| EPA01_3       | Escenario aleatorio | Crear una página, darle al botón de preview y luego ser publicada                                            |
| EPA02_1       | Pool de datos a Priori | Crear una página con sólo título y texto en el cuerpo satisfactoriamente y publicarla                                          |
| EPA02_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con sólo título y texto en el cuerpo satisfactoriamente y publicarla                         |
| EPA02_3       | Escenario aleatorio | Crear una página con sólo título y texto en el cuerpo satisfactoriamente y publicarla                                             |
| EPA03_1       | Pool de datos a Priori | Crear una página con una imagen adjunta                                          |
| EPA03_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con una imagen adjunta                         |
| EPA03_3       | Escenario aleatorio | Crear una página con una imagen adjunta                                             |
| EPA04_1       | Pool de datos a Priori | Crear una página con un audio adjunto                                          |
| EPA04_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con un audio adjunto                         |
| EPA04_3       | Escenario aleatorio | Crear una página con un audio adjunto                                             |
| EPA05_1       | Pool de datos a Priori | Crear una página con título, texto en el cuerpo y una URL customizada y publicarla                                          |
| EPA05_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con título, texto en el cuerpo y una URL customizada y publicarla                         |
| EPA05_3       | Escenario aleatorio | Crear una página con título, texto en el cuerpo y una URL customizada y publicarla                                             |
| EPA06_1       | Pool de datos a Priori | Crear una página con título y texto en el cuerpo para sólo miembros                                          |
| EPA06_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con título y texto en el cuerpo para sólo miembros                         |
| EPA06_3       | Escenario aleatorio | Crear una página con título y texto en el cuerpo para sólo miembros                                             |
| EPA07_1       | Pool de datos a Priori | Crear una página con título y texto en el cuerpo para sólo miembros pagos                                          |
| EPA07_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con título y texto en el cuerpo para sólo miembros pagos                         |
| EPA07_3       | Escenario aleatorio | Crear una página con título y texto en el cuerpo para sólo miembros pagos                                             |
| EPA08_1       | Pool de datos a Priori | Crear una página con título, texto en el cuerpo y excerpt                                          |
| EPA08_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con título, texto en el cuerpo y excerpt                         |
| EPA08_3       | Escenario aleatorio | Crear una página con título, texto en el cuerpo y excerpt                                             |
| EPA09_1       | Pool de datos a Priori | Crear una página con título y texto en el cuerpo escondiendo el título y la imagen desctacada    |
| EPA09_2       | Pool de datos pseudo aleatorio dinámico | Crear una página con título y texto en el cuerpo escondiendo el título y la imagen desctacada  |
| EPA09_3       | Escenario aleatorio | Crear una página con título y texto en el cuerpo escondiendo el título y la imagen desctacada    |
| EPA10_1       | Pool de datos a Priori | Crear una página destacada    |
| EPA10_2       | Pool de datos pseudo aleatorio dinámico | Crear una página destacada    |
| EPA10_3       | Escenario aleatorio | Crear una página destacada    |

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