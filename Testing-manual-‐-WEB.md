# Página de Inicio

#### Descripción General
El objetivo es testear el correcto funcionamiento de la primera página que ven los usuarios al acceder al sitio. Se realizaron los casos de prueba de funcionalidad específicos para la página de inicio.

#### Entorno de Pruebas
Utilizamos un navegador web cualquiera, preferentemente Chrome o Edge.

#### Tipos de Pruebas Manuales Realizadas
* Testing de carga de la Página de Inicio.
* Validación de funcionalidades del carrito.
* Testing de login de Administrador.
* Verificación de funciones de admin.

#### Escenarios de Prueba 1 - **Página de Inicio**

| Número | Escenario                              | Acción                                                                                           | Resultado Esperado                                             | Mensaje de Error                                 |
|--------|----------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------------------------|
| 1      | Ingresar al sitio web      | Abrir el navegador web. Ingresar la URL del sitio web. Observar que la página de inicio se cargue completamente.                                                                 | El sitio se carga y visualiza correctamente                                      | NC |
| 2      | Verificación de Enlaces                          | Navegar a la página de inicio. Hacer clic en cada enlace presente en la página. | Todos los enlaces conducen a las páginas correspondientes (páginas en proceso) | NC |

#### Escenarios de Prueba 2 - **Carrito de compras**

| Número | Escenario                              | Acción                                                                                           | Resultado Esperado                                             | Mensaje de Error                                 |
|--------|----------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------------------------|
| 1      | Agregar Producto al Carrito                          | Navegar a la página de una sección o libro en particular. Hacer clic en el botón "Agregar al Carrito". Verificar que el producto se agregue al carrito correctamente. | El producto se agrega al carrito. El contador de artículos en el carrito se actualiza correctamente. | NC |
| 2      | Actualizar Cantidad de Productos en el Carrito | Navegar al carrito de compras. Modificar la cantidad de un producto en el carrito. Verificar que la cantidad se actualice correctamente. | La cantidad de productos se actualiza. El precio total se recalcula correctamente. | NC |
| 3      | Eliminar Producto del Carrito | Navegar al carrito de compras. Eliminar un producto del carrito haciendo clic en el botón de eliminar. Verificar que el producto se elimine correctamente del carrito. | El producto se elimina y se actualiza el contenido del carrito. | NC |
| 4      | Proceso de Pago | Iniciar el proceso de pago. Verificar que se muestren todos los productos seleccionados en el resumen de la orden. | Todos los productos seleccionados se muestran correctamente en la página de resumen de la orden. | NC |
| 5      | Detalles del pago | Iniciar el proceso de pago desde el carrito. Ingresar la información de envío y facturación. Seleccionar el método de pago y completar los detalles. | Se realiza el proceso de pago sin problemas. Se recibe una confirmación de la orden. | NC |
| 6      | Gestión de Métodos de Pago | Navegar a la sección métodos de pago. Agregar un nuevo método de pago. Editar los detalles de un método de pago existente. | Los usuarios pueden gestionar sus métodos de pago correctamente. | NC |

#### Escenarios de Prueba 3 - **Panel administrador**

| Número | Escenario                              | Acción                                                                                           | Resultado Esperado                                             | Mensaje de Error                                 |
|--------|----------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------------------------|
| 1      | Panel de Administración                          | Acceder al panel de administración. Ingresar con las credenciales de administrador. Iniciar sesión. | Los administradores pueden iniciar sesión correctamente en el panel de administración. | NC |
| 2      | Agregar usuarios                          | Acceder a la sección gestión de usuarios. Agregar un nuevo usuario.  | Los administradores pueden agregar usuarios correctamente en el sistema. | NC |
| 3      | Publicación de Contenido                          | Acceder a la sección de gestión de contenido. Crear una nueva publicación o página. | Los administradores pueden crear contenido y se reflejan correctamente en el sitio web. | NC |


#### Escenarios de Prueba 4 - **Buscador de libros**
| Número | Escenario                              | Acción                                                                                           | Resultado Esperado                                             | Resultado                                 |
|--------|----------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------------------------|
| 1      | Búsqueda por Título       | Ingresar  "Cien años de soledad" en el buscador                                                                 | Muestra libros que coinciden con cuento                                       | Muestra el libro "Cien años de soledad" |
| 2      | Búsqueda por Autor                          | Ingresar "Gabriel García Márquez" en el buscador                                                               | Muestra libros de el autor ingresador                                   | Muestra libros de "Gabriel García Márquez"           |
| 3      | Búsqueda por ISBN     | Ingresar "9783140464079" en el buscador correspondiente al ISBN                                                                | Encontrar el libro "El principito"                                       | Muestra libro "El Principito" |
