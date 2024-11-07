# Funcionalidades
1. Crear un post: crea una nueva entrada en el blog, ya sea referente a artículos, guías, reseñas, historias, consejos, recetas, etc, y pueden usar variedad de elementos, como imágenes, videos, enlaces, y otros medios para mantener a los lectores interesados.

2. Crear una página: crea una página para publicar contenido estático e independiente del sitio como: about us, páginas de contacto, landing, páginas de términos y condiciones, etc.

3. Crear un tag: crea un tag para organizar el contenido de Ghost y posteriormente ser añadidos a los posts.

4. Crear un miembro: crea un nuevo miembro en la aplicación con el fin de tener administrar, moderar y rastrearlos.

5. Crear vista de posts: en la página de posts, cuando se organizan, o filtran, se puede crear una vista que guarda esta configuración. Esta vista permite configurar un nombre y un color para la vista creada.

# Escenarios

| Identificador | Funcionalidad asociada | Descripción |
|---------------|------------------------|-------------|
| ID1           | Crear un post          | Crear un post para ser publicado más tarde            |
| ID2           | Crear un post          | Crear un post para ser publicado inmediatamente            |
| ID3           | Crear un post          | Crear un post con imagen adjunta                      |
| ID4           | Crear un post          | Al crear un post sin escribir un título ni cuerpo de post no se muestra el botón de publicar      |
| ID5           | Crear una página       | Crear una página, darle al botón de preview y luego ser publicada            |
| ID6           | Crear una página       | Crear una página con sólo título y texto en el cuerpo satisfactoriamente y publicarla      |
| ID7           | Crear una página       | Crear una página con una imagen adjunta           |
| ID8           | Crear una página       | Crear una página con un audio adjunto         |
| ID9           | Crear un tag           | Crear un tag modificando su slug con caracteres especiales                   |
| ID10          | Crear un tag           | Crear un tag con nombre existente            |
| ID11          | Crear un tag           | Crear un tag con un nombre satisfactoriamente                                              |
| ID12          | Crear un tag           | Crear tag con metadata            |
| ID13          | Crear un miembro       | Crear miembro con un correo válido se crea satisfactoriamente         |
| ID14          | Crear un miembro       | Crear miembro sin correo muestra un mensaje de error           |
| ID15          | Crear un miembro       | La imagen del miembro debería tener las iniciales del primer y último nombre            |
| ID16          | Crear un miembro       | Si el miembro tiene un sólo nombre la imagen debería tener una sola inicial            |
| ID17          | Crear vista de posts   | Vista creada se despliega cuando se le asigna un nombre y se hace click en guardar          |
| ID18          | Crear vista de posts   | Al intentar crear una vista sin un nombre se muestra un mensaje de error           |
| ID19          | Crear vista de posts   | Al presionar el botón "cancel" se cierra el modal de creación de vista            |
| ID20          | Crear vista de posts   | El botón de crear vista se muestra al seleccionar el filtro "public" dentro del desplegable "all access"   |