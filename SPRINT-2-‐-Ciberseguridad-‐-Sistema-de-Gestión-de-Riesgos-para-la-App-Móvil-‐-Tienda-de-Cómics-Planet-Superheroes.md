## 1. Reconocer los Activos
* Descripción: Identificar los recursos más importantes que deben ser protegidos.
* Datos de usuario (nombre, apellido, email, dirección).
* Inventario de cómics.
* Funciones de pago (si se llega a integrar más adelante).
* Código fuente (protegido en un repositorio como GitHub o GitLab).
* Frecuencia de revisión: Revisión al inicio del proyecto y cada vez que se añadan nuevas funcionalidades críticas.
* Responsable: Todo el equipo, con un enfoque en los roles de desarrollo y mantenimiento del código.

## 2. Evaluar los Riesgos
* Descripción: Identificar posibles amenazas que podrían afectar los activos:
* Inyección SQL (SQL Injection): Posible riesgo si interactúan con bases de datos sin validación adecuada.
* Ataques de fuerza bruta: Para las funcionalidades de login.
* Acceso no autorizado al código fuente (pushes directos sin revisión).
* Frecuencia de evaluación: Evaluar antes de cada entrega o sprint, especialmente cuando se agreguen nuevas características.
* Responsable: Desarrolladores y testers del proyecto.

## 3. Establecer Políticas que se Alineen con los Objetivos del Proyecto
* Descripción: Definir políticas que aseguren el funcionamiento seguro de la aplicación:
* Asegurarse de que las contraseñas de usuarios estén cifradas.
* Proteger los datos de los usuarios a través de HTTPS.
* Revisar el código antes de que se haga push a la rama principal (GitHub).
* Frecuencia de revisión: Mensual o cada vez que se introduzcan cambios importantes en el sistema.
* Responsable: Desarrolladores.

## 4. Capacitación
* Descripción: Formación en prácticas básicas de ciberseguridad, enfocándose en:
* Cómo escribir código seguro (evitar vulnerabilidades como SQL Injection).
* Buenas prácticas de control de acceso y manejo de contraseñas.
* Uso seguro de GitHub para el control de versiones.
* Frecuencia: Sesiones informales cada 3 meses o al inicio de cada sprint.
* Responsable: Todo el equipo, pueden usar tutoriales y documentación gratuita.

## 5. Respuesta a Incidentes
* Descripción: Tener un plan básico en caso de problemas de seguridad:
* Si ocurre una fuga de datos o un acceso no autorizado, asegurarse de notificar al equipo inmediatamente.
* Documentar el incidente y corregir los problemas de seguridad (por ejemplo, arreglar el código).
* Restaurar los datos desde copias de seguridad.
* Frecuencia de revisión: Después de cada incidente y cada 6 meses.
* Responsable: Desarrolladores y administradores del repositorio.

## 6. Monitoreo
* Descripción: Mantener un seguimiento básico del proyecto:
* Revisión de logs del servidor.
* Supervisión del repositorio para verificar que los cambios en el código sean legítimos.
* Frecuencia: Semanal o después de cada push importante.
* Responsable: Desarrolladores y administradores del repositorio.

## 7. Normas
* Descripción: Asegurarse de seguir buenas prácticas de seguridad en línea:
* Cumplir con normativas locales o internacionales de privacidad.
* Publicar una política de privacidad clara para los usuarios.
* Frecuencia de revisión: Anual o según la introducción de nuevas normativas.
* Responsable: Desarrolladores y líderes del proyecto.

## 8. Plan de Recuperación
* Descripción: Definir qué hacer en caso de fallas técnicas:
* Implementar backups del código fuente y de la base de datos.
* Tener un plan de restauración para continuar el proyecto si algo sale mal (ciberataques, fallas técnicas).
* Frecuencia de pruebas: Semestral.
* Responsable: Desarrolladores y administradores del repositorio.

## 9. Gestión de Acceso y Privilegios
* Descripción: Asegurar que solo los miembros del equipo con permisos adecuados puedan modificar el código:
* * Habilitar revisiones de código obligatorias para los pull requests (no permitir pushes directos a la rama principal).
* * Utilizar autenticación multifactor (MFA) para proteger el acceso al repositorio.
* * Revisar regularmente quién tiene acceso al código y limitar los permisos innecesarios.
* Frecuencia de revisión: Trimestral.
* Responsable: Administradores del repositorio.

## 10. Protección del Repositorio
* Descripción: Implementar políticas para proteger la rama principal (main):
* Usar reglas de protección en la rama main, asegurando que solo se pueda modificar mediante pull requests revisados.
* Evitar force pushes en la rama principal para proteger el historial de cambios.
* Frecuencia de revisión: Con cada entrega de código (al finalizar cada sprint).
* Responsable: Administradores del repositorio y desarrolladores.
