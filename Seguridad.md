# Web Site

#### Se aplicó el uso de Guards en Angular, protegiendo las rutas a nivel de la UI. 
Los Guards en Angular son interfaces que se encargan de dar o no dar acceso a rutas dependiendo de la autenticación del usuario.
Actualmente, en nuestro sitio web, si no somos autenticados a través de los servicios correspondientes, la aplicación no nos dará acceso a la vista de "Mi cuenta", implementada en el path "/user", generando un redireccionamiento al formulario de login.

Estos Guards se implementan mediante servicios que pueden activar o desactivar el acceso a ciertas rutas.

En nuestro proyecto, se utilizaron Guards para proteger las rutas críticas de la siguiente manera:

1. **Implementación de Guards**:
   - Se creó un servicio de Guard que implementa la interfaz `CanActivate`. Esta interfaz define el método `canActivate`, el cual devuelve un valor booleano o un Observable/Promise que resuelve a un valor booleano.
   - En el método `canActivate`, se verificó si el usuario está autenticado mediante un servicio de autenticación.


   ```typescript
   import { Injectable } from '@angular/core';
   import { CanActivate, Router } from '@angular/router';
   import { AuthService } from './auth.service';

   @Injectable({
     providedIn: 'root'
   })
   export class AuthGuard implements CanActivate {

     constructor(private authService: AuthService, private router: Router) {}

     canActivate(): boolean {
       if (this.authService.isAuthenticated()) {
         return true;
       } else {
         this.router.navigate(['/login']);
         return false;
       }
     }
   }

2. **Protección de Rutas**:
   - Se configuraron las rutas en el módulo de rutas (AppRoutingModule) para usar el Guard. Las rutas que requieren autenticación fueron protegidas asignando el Guard a su propiedad `canActivate`.


   ```typescript
   import { NgModule } from '@angular/core';
   import { RouterModule, Routes } from '@angular/router';
   import { AuthGuard } from './auth.guard';
   import { UserComponent } from './user/user.component';
   import { LoginComponent } from './login/login.component';

   const routes: Routes = [
     { path: 'user', component: UserComponent, canActivate: [AuthGuard] },
     { path: 'login', component: LoginComponent },
     { path: '', redirectTo: '/login', pathMatch: 'full' }
   ];

   @NgModule({
     imports: [RouterModule.forRoot(routes)],
     exports: [RouterModule]
   })
   export class AppRoutingModule { }

3. **Proceso de Autenticación**:
   - El `AuthService` es responsable de manejar la lógica de autenticación. Este servicio verifica si el usuario está autenticado, generalmente comprobando un token almacenado en el localStorage o sessionStorage.


   ```typescript
   import { Injectable } from '@angular/core';

   @Injectable({
     providedIn: 'root'
   })
   export class AuthService {

     constructor() {}

     isAuthenticated(): boolean {
       // Lógica para verificar si el usuario está autenticado
       return !!localStorage.getItem('token');
     }

     login(username: string, password: string): void {
       // Lógica de autenticación y almacenamiento del token
       localStorage.setItem('token', 'your-token');
     }

     logout(): void {
       localStorage.removeItem('token');
     }
   }

Con esta configuración, nos aseguramos de que solo los usuarios autenticados puedan acceder a las vistas protegidas, como "Mi cuenta", redirigiendo a los usuarios no autenticados al formulario de login. Esto proporciona una capa de seguridad en la interfaz de usuario de nuestra aplicación.


# API Endpoints

#### Se implementó la autenticación básica (Basic Authentication) en Django para proteger los endpoints de la API.

La autenticación básica en Django se utiliza para restringir el acceso a los endpoints de la API, asegurando que solo los usuarios autenticados puedan interactuar con ellos. Este mecanismo requiere que los clientes envíen un encabezado `Authorization` con sus credenciales (nombre de usuario y contraseña) codificadas en base64 en cada solicitud.

En nuestro proyecto, se configuró la autenticación básica de la siguiente manera:

1. **Configuración del Middleware**:
   En el archivo `settings.py`, se añadió `rest_framework.authentication.BasicAuthentication` en la configuración de `DEFAULT_AUTHENTICATION_CLASSES` del framework Django Rest Framework (DRF):

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_AUTHENTICATION_CLASSES': [
           'rest_framework.authentication.BasicAuthentication',
       ],
       'DEFAULT_PERMISSION_CLASSES': [
           'rest_framework.permissions.IsAuthenticated',
       ],
   }

2. **Protección de los Endpoints**:
   Con esta configuración, todos los endpoints de la API requieren autenticación. Si un usuario no está autenticado, recibirá una respuesta con el código de estado HTTP 401 (Unauthorized).

3. **Proceso de Autenticación**:
   - Cuando el cliente intenta acceder a un endpoint protegido, debe incluir el encabezado `Authorization` en la solicitud HTTP. El formato del encabezado es `Authorization: Basic <credentials>`, donde `<credentials>` es la cadena resultante de concatenar el nombre de usuario y la contraseña con dos puntos (`username:password`), y luego codificar esta cadena en base64.
   - Django decodifica las credenciales y verifica que el usuario existe y que la contraseña es correcta.
   - Si las credenciales son válidas, el usuario obtiene acceso al endpoint. De lo contrario, se le deniega el acceso.

Ejemplo de una solicitud con autenticación básica usando `curl`:

```sh
curl -u username:password http://yourdomain.com/api/your-endpoint/
```

Con esta configuración, garantizamos que solo los usuarios autenticados puedan interactuar con los datos sensibles a través de nuestra API, proporcionando una capa adicional de seguridad en nuestra aplicación.

# App mobile

#### Se implementó la librería BCrypt en Java para hashing de passwords.
Actualmente la aplicación guarda las contraseñas de cada usuario aplicando un algoritmo de cifrado Blowfish que genera un hash. De esta manera, las contraseñas no son guardadas en texto plano y por más que un administrador con permisos tenga acceso a estos datos, no podrá conocer dichas claves originales.