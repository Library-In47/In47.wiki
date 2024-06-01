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




# Casos de Prueba
#### Caso de Prueba 1: Carga de la Página de Inicio
#### Descripción: Verificar que la página de inicio se cargue correctamente y sin errores.

Pasos:

* Abrir el navegador web.
* Ingresar la URL del sitio web.
* Observar que la página de inicio se cargue completamente.

#### Resultado Esperado: La página de inicio se carga sin errores y muestra todos los elementos correctamente (encabezado, menú de navegación, imágenes, texto, etc.).
https://drive.google.com/drive/folders/16AQz1wSy4XAIg_B81jemtruSYQa8aaTd


#### Caso de Prueba 2: Verificación de Enlaces
#### Descripción: Verificar que todos los enlaces de la página de inicio funcionen correctamente.

Pasos:

* Navegar a la página de inicio.
* Hacer clic en cada enlace presente en la página.

#### Resultado Esperado: Todos los enlaces conducen a las páginas correspondientes sin errores de enlace o página no encontrada. (FALTAN CREAR PAGINAS DE LAS SECCIONES ESPECIFICAS DE LOS LIBROS; POR ELLO CONDUCE A PÁGINAS VACIAS).

https://drive.google.com/drive/folders/16AQz1wSy4XAIg_B81jemtruSYQa8aaTd



# Casos de Prueba de Funcionalidad - Carrito de Compras
#### Descripción General
El carrito de compras es una parte crítica de la funcionalidad de nuestro sitio web de comercio de libros. En esta sección documentaré los casos de prueba de funcionalidad específicos para el carrito de compras.

# Casos de Prueba
#### Caso de Prueba 1: Agregar Producto al Carrito
#### Descripción: Verificar que los usuarios puedan agregar productos al carrito de compras.

Pasos:

* Navegar a la página de una sección o libro en particular.
* Hacer clic en el botón "Agregar al Carrito".
* Verificar que el producto se agregue al carrito correctamente.

#### Resultado Esperado: El producto se agrega al carrito y se muestra la confirmación. El contador de artículos en el carrito se actualiza correctamente.

#### Caso de Prueba 2: Actualizar Cantidad de Productos en el Carrito
#### Descripción: Verificar que los usuarios puedan actualizar la cantidad de productos en el carrito.

Pasos:

* Navegar al carrito de compras.
* Modificar la cantidad de un producto en el carrito.
* Verificar que la cantidad se actualice correctamente.

#### Resultado Esperado: La cantidad de productos en el carrito se actualiza según la entrada del usuario. El precio total se recalcula correctamente.

#### Caso de Prueba 3: Eliminar Producto del Carrito
#### Descripción: Verificar que los usuarios puedan eliminar productos del carrito de compras.

Pasos:

* Navegar al carrito de compras.
* Eliminar un producto del carrito haciendo clic en el botón de eliminar.
* Verificar que el producto se elimine correctamente del carrito.

#### Resultado Esperado: El producto se elimina del carrito y se actualiza el contenido del carrito.

# Casos de Prueba de Funcionalidad - Proceso de Pago
#### Descripción General
El proceso de pago es una parte crítica de cualquier sitio web de comercio. En esta sección documentaré los casos de prueba de funcionalidad específicos para el proceso de pago.

# Casos de Prueba
#### Caso de Prueba 1: Selección de Productos para Comprar
#### Descripción: Verificar que los usuarios puedan seleccionar productos para comprar durante el proceso de pago.

Pasos:

* Agregar productos al carrito de compras.
* Iniciar el proceso de pago.
* Verificar que se muestren todos los productos seleccionados en la página de resumen de la orden.

#### Resultado Esperado: Todos los productos seleccionados se muestran correctamente en la página de resumen de la orden.

#### Caso de Prueba 2: Proceso de Pago Paso a Paso
####Descripción: Verificar que los usuarios puedan completar el proceso de pago paso a paso.

Pasos:

* Iniciar el proceso de pago desde el carrito.
* Ingresar la información de envío y facturación.
* Seleccionar el método de pago y completar los detalles.
* Revisar y confirmar la orden.

#### Resultado Esperado: El usuario puede completar cada paso del proceso de pago sin problemas y recibe una confirmación de la orden.

#### Caso de Prueba 3: Gestión de Métodos de Pago
#### Descripción: Verificar que los usuarios puedan agregar, editar y eliminar métodos de pago durante el proceso de pago.

Pasos:

* Navegar a la sección de métodos de pago.
* Agregar un nuevo método de pago.
* Editar los detalles de un método de pago existente.
* Eliminar un método de pago existente.

#### Resultado Esperado: Los usuarios pueden gestionar sus métodos de pago de manera efectiva y los cambios se reflejan correctamente en el proceso de pago.

https://drive.google.com/drive/folders/16AQz1wSy4XAIg_B81jemtruSYQa8aaTd

# Casos de Prueba de Funcionalidad - Panel de Administración
#### Descripción General
El panel de administración es una parte del sitio web que permite a los administradores gestionar contenido, usuarios y configuraciones. En esta sección documentaré los casos de prueba de funcionalidad específicos para el panel de administración.

# Casos de Prueba
#### Caso de Prueba 1: Inicio de Sesión en el Panel de Administración
#### Descripción: Verificar que los administradores puedan iniciar sesión en el panel de administración.

Pasos:

* Acceder a la página de inicio de sesión del panel de administración.
* Ingresar las credenciales de administrador (nombre de usuario y contraseña).
* Iniciar sesión en el panel de administración.

#### Resultado Esperado: Los administradores pueden iniciar sesión correctamente en el panel de administración.

#### Caso de Prueba 2: Gestión de Usuarios
#### Descripción: Verificar que los administradores puedan gestionar usuarios en el panel de administración.

Pasos:

* Acceder a la sección de gestión de usuarios.
* Agregar un nuevo usuario.
* Editar los detalles de un usuario existente.
* Eliminar un usuario existente.

#### Resultado Esperado: Los administradores pueden gestionar usuarios de manera efectiva y los cambios se reflejan correctamente en el sistema.

#### Caso de Prueba 3: Publicación de Contenido
#### Descripción: Verificar que los administradores puedan publicar contenido en el sitio web a través del panel de administración.

Pasos:

* Acceder a la sección de gestión de contenido.
* Crear una nueva publicación o página.
* Editar una publicación o página existente.
* Eliminar una publicación o página existente.

#### Resultado Esperado: Los administradores pueden crear, editar y eliminar contenido de manera efectiva y los cambios se reflejan correctamente en el sitio web.




