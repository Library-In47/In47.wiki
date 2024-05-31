# Registro y login

#### Descripción General
El objetivo es testear la funcionalidad de registro y login de usuarios en la aplicación móvil. Se realizaron pruebas manuales para asegurarse de que todos los campos de entrada funcionan correctamente y que las validaciones se ejecutan como se espera.

#### Entorno de Pruebas
Utilizamos el emulador de android studio, con el dispositivo Pixel 3.  

#### Tipos de Pruebas Manuales Realizadas
* Testing de campos obligatorios
* Testing de validaciones de campos (cantidad de caracteres, formato de email)
* Validación de contraseñas
* Verificación de resultado y mensaje esperado.

#### Escenarios de Prueba 1 - **Registro**

| Número | Escenario                              | Acción                                                                                           | Resultado Esperado                                             | Mensaje de Error                                 |
|--------|----------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------|--------------------------------------------------|
| 1      | Nombre con menos de 3 caracteres       | Ingresar "Jo" en el campo Nombre                                                                 | Muestra mensaje de error                                       | El nombre y el apellido deben tener al menos 3 letras. |
| 2      | Nombre válido                          | Ingresar "Juan" en el campo Nombre                                                               | Acepta el nombre sin errores                                  | -                                              |
| 3      | Apellido con menos de 3 caracteres     | Ingresar "Do" en el campo Apellido                                                               | Muestra mensaje de error                                       | El nombre y el apellido deben tener al menos 3 letras. |
| 4      | Apellido válido                        | Ingresar "Doe" en el campo Apellido                                                              | Acepta el apellido sin errores                                | -                                              |
| 5      | Email vacío                            | Dejar el campo Email vacío y presionar registrar                                                 | Muestra mensaje de error                                       | Por favor, rellena todos los campos.             |
| 6      | Email inválido                         | Ingresar "juan@doe" en el campo Email                                                            | Muestra mensaje de error                                       | Por favor, ingresa un correo electrónico válido. |
| 7      | Email válido                           | Ingresar "juan.doe@example.com" en el campo Email                                                | Acepta el email sin errores                                   | -                                              |
| 8      | Contraseña con menos de 6 caracteres   | Ingresar "12345" en el campo Contraseña                                                          | Muestra mensaje de error                                       | La contraseña debe tener al menos 6 caracteres.  |
| 9      | Contraseña válida                      | Ingresar "123456" en el campo Contraseña                                                         | Acepta la contraseña sin errores                              | -                                             |
| 10     | Repetir contraseña no coincidente      | Ingresar "1234567" en el campo Repite la contraseña                                              | Muestra mensaje de error                                       | Las contraseñas no coinciden.                    |
| 11     | Repetir contraseña coincidente         | Ingresar "123456" en el campo Repite la contraseña                                               | Acepta la contraseña sin errores                              |-                                              |
| 12     | Email duplicado                        | Ingresar un email ya registrado y presionar registrar                                            | Muestra mensaje de error                                       | Este correo electrónico ya está registrado.      |
| 13     | Registro exitoso                       | Ingresar datos válidos en todos los campos y presionar registrar                                 | Registra el usuario y redirecciona a la pantalla de inicio de sesión | -                                              |

***



#### Escenarios de Prueba 2 - **Login**

| Número | Escenario                              | Acción                                                                                           | Resultado Esperado                                             | Mensaje de Error                                                |
|--------|----------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------|-----------------------------------------------------------------|
| 1      | Email vacío                            | Dejar el campo Email vacío y presionar Entrar                                                    | Muestra mensaje de error                                       | Por favor, ingresa tu correo electrónico.                       |
| 2      | Email inválido                         | Ingresar "juan@doe" en el campo Email                                                            | Muestra mensaje de error                                       | Por favor, ingresa un correo electrónico válido.                |
| 3      | Email válido                           | Ingresar "juan.doe@example.com" en el campo Email                                                | Acepta el email sin errores                                    | -                                                               |
| 4      | Contraseña vacía                       | Dejar el campo Contraseña vacío y presionar Entrar                                               | Muestra mensaje de error                                       | Por favor, ingresa tu contraseña.                               |
| 5      | Contraseña incorrecta                  | Ingresar una contraseña incorrecta para un email registrado                                      | Muestra mensaje de error                                       | Error, verifique los datos de inicio de sesión y vuelva a intentarlo |
| 6      | Email y contraseña válidos             | Ingresar un email y contraseña válidos y presionar Entrar                                        | Redirige a la pantalla principal sin errores                   | -                                                               |