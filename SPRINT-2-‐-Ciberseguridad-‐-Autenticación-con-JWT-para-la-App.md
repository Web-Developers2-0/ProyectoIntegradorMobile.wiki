En el contexto de nuestra tienda de cómics, hemos implementado la autenticación utilizando JSON Web Tokens (JWT) para garantizar la seguridad de las sesiones de los usuarios. Esta elección no solo fortalece la seguridad del sistema, sino que también mejora la eficiencia y escalabilidad de la aplicación. A continuación, se detallan los aspectos técnicos y cómo se implementa JWT en nuestro flujo de autenticación:

## 1. Proceso de Autenticación con JWT
El proceso de autenticación con JWT en la aplicación sigue una serie de pasos detallados en el flujo de login del usuario:

Solicitar Token de Autenticación: Cuando un usuario intenta iniciar sesión, envía sus credenciales (correo electrónico y contraseña) al servidor a través del modelo LoginRequest. El servidor verifica las credenciales en la base de datos y, si son correctas, genera un token JWT.

Estructura del JWT: El token incluye información esencial del usuario, como su email y roles, junto con una firma criptográfica que garantiza la integridad del token y evita su manipulación. Este JWT es devuelto en la respuesta HTTP, dentro de la clase LoginResponse, que contiene el token como atributo.

Transporte Seguro: El token JWT es utilizado en todas las solicitudes subsecuentes que el cliente realiza a las APIs protegidas de la aplicación. El token es añadido automáticamente en el encabezado de las solicitudes HTTP a través del interceptor AuthInterceptor, que incluye el header Authorization: Bearer <token> para autenticar las solicitudes.

## 2. Código Implementado para la Autenticación
Modelo de LoginRequest y LoginResponse: En el código de nuestra aplicación, se definen las clases LoginRequest y LoginResponse, las cuales gestionan los datos necesarios para la autenticación. LoginRequest recoge el correo electrónico y la contraseña del usuario, mientras que LoginResponse almacena el JWT devuelto por el servidor tras un login exitoso.

Intercepción de Solicitudes con el Token JWT: Utilizamos la clase AuthInterceptor para interceptar todas las solicitudes HTTP y añadir el token JWT en las cabeceras. Esto permite que el servidor reconozca que la solicitud proviene de un usuario autenticado.

Validación de Sesión: Cada vez que el usuario interactúa con áreas restringidas de la aplicación, el token es validado. Si es válido, el acceso es permitido; de lo contrario, se requiere una nueva autenticación.

## 3. Ventajas de JWT en la Seguridad
Firma Criptográfica: El JWT está firmado utilizando un algoritmo como HMAC SHA256, lo que asegura que no puede ser alterado en tránsito. Cualquier cambio en el contenido del token invalida la firma, protegiendo los datos del usuario.

Sin Necesidad de Almacenamiento de Sesiones en el Servidor: A diferencia de las sesiones tradicionales, JWT almacena la información del usuario en el propio token, evitando la necesidad de bases de datos centralizadas de sesiones, lo que reduce los puntos vulnerables.

Autorización Basada en Roles: Además de la autenticación, JWT nos permite implementar un sistema de autorización robusto. En nuestro proyecto, utilizamos el JWT para gestionar permisos basados en los roles de usuario (como cliente, administrador, etc.), lo que asegura que los usuarios solo tengan acceso a las funcionalidades correspondientes a su rol.

## 4. Política de Expiración de Token
Para mejorar la seguridad, implementamos una política de expiración de tokens. El JWT está configurado para expirar tras un período definido. Esto asegura que, aunque el token sea robado, no pueda ser utilizado indefinidamente. Una vez expirado, el usuario deberá autenticarse nuevamente.