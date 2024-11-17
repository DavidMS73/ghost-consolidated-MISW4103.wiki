# Funcionalidades
1. Crear un post: crea una nueva entrada en el blog, ya sea referente a artículos, guías, reseñas, historias, consejos, recetas, etc, y pueden usar variedad de elementos, como imágenes, videos, enlaces, y otros medios para mantener a los lectores interesados.

2. Crear una página: crea una página para publicar contenido estático e independiente del sitio como: about us, páginas de contacto, landing, páginas de términos y condiciones, etc.

3. Crear un tag: crea un tag para organizar el contenido de Ghost y posteriormente ser añadidos a los posts.

4. Crear un miembro: crea un nuevo miembro en la aplicación con el fin de tener administrar, moderar y rastrearlos.

5. Crear vista de posts: en la página de posts, cuando se organizan, o filtran, se puede crear una vista que guarda esta configuración. Esta vista permite configurar un nombre y un color para la vista creada.

# Escenarios

| Identificador | Funcionalidad asociada | Descripción |
|---------------|------------------------|-------------|
| E001          | Crear un post          | Crear un post para ser publicado más tarde            |
| E002          | Crear un post          | Crear un post para ser publicado inmediatamente            |
| E003           | Crear un post          | Crear un post con imagen destacada adjunta                      |
| E004           | Crear un post          | Al crear un post sin escribir un título pero si cuerpo de post y se publica, se muestra (Untitled) |
| E005           | Crear una página       | Crear una página, darle al botón de preview y luego ser publicada            |
| E006.1         | Crear una página       | Crear una página con sólo título y texto en el cuerpo satisfactoriamente y publicarla      |
| E006.2         | Crear una página       | Crear una página con título, texto en el cuerpo y una URL customizada y publicarla      |
| E007           | Crear una página       | Crear una página con una imagen adjunta           |
| E008           | Crear una página       | Crear una página con un audio adjunto         |
| E009           | Crear un tag           | Crear un tag modificando su slug con caracteres especiales                   |
| E010          | Crear un tag           | Crear un tag con nombre existente            |
| E011          | Crear un tag           | Crear un tag con un nombre satisfactoriamente                                              |
| E012          | Crear un tag           | Crear tag con metadata            |
| E013          | Crear un miembro       | Crear miembro con un correo válido se crea satisfactoriamente         |
| E014          | Crear un miembro       | Crear miembro sin correo muestra un mensaje de error           |
| E015          | Crear un miembro       | La imagen del miembro debería tener las iniciales del primer y último nombre            |
| E016          | Crear un miembro       | Si el miembro tiene un sólo nombre la imagen debería tener una sola inicial            |
| E017          | Crear vista de posts   | Vista creada se despliega cuando se le asigna un nombre y se hace click en guardar          |
| E018          | Crear vista de posts   | Al intentar crear una vista sin un nombre se muestra un mensaje de error           |
| E019          | Crear vista de posts   | Al presionar el botón "cancel" se cierra el modal de creación de vista            |
| E020          | Crear vista de posts   | El botón de crear vista se muestra al seleccionar el filtro "public" dentro del desplegable "all access"   |