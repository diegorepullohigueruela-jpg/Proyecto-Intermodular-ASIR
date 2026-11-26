# Solución de Implantación de Aplicaciones Web (IAW)

## 1. Descripción de la solución

La solución propuesta consiste en desarrollar una plataforma web destinada a facilitar la gestión y comunicación de la comunidad de vecinos.

La aplicación permitirá centralizar diferentes servicios comunitarios, como la consulta de avisos, la gestión de incidencias, la reserva de zonas comunes y el acceso a documentos importantes.

La plataforma estará diseñada para que los vecinos puedan acceder a la información de forma sencilla, mientras que el administrador y el presidente dispondrán de herramientas específicas para gestionar y supervisar las actividades de la comunidad.

La aplicación utilizará tecnologías web y estará conectada con la base de datos MySQL definida en la solución de ASGBD.

## 2. Funcionalidades de la plataforma web

La plataforma web contará con diferentes funcionalidades destinadas a facilitar la gestión de la comunidad de vecinos.

Las principales funcionalidades serán:

| Funcionalidad | Descripción |
|---|---|
| Inicio de sesión | Permitir el acceso mediante cuentas de usuario. |
| Tablón de anuncios | Consultar avisos y comunicados de la comunidad. |
| Gestión de incidencias | Registrar y consultar problemas relacionados con las instalaciones comunitarias. |
| Reserva de zonas comunes | Solicitar reservas de espacios como la piscina o la sala de reuniones. |
| Consulta de documentos | Acceder a actas, normas y documentación autorizada. |
| Gestión de usuarios | Administrar las cuentas y los permisos de acceso. |

Estas funcionalidades estarán adaptadas a los diferentes perfiles de usuario, permitiendo que cada persona disponga de las opciones necesarias según sus responsabilidades dentro de la comunidad.

## 3. Tecnologías utilizadas

Para desarrollar la plataforma web se utilizarán diferentes tecnologías que permitirán crear una aplicación funcional, accesible y conectada con la base de datos.

Las tecnologías principales serán:

| Tecnología | Utilización |
|---|---|
| HTML5 | Crear la estructura y el contenido de las páginas web. |
| CSS3 | Diseñar la apariencia visual y adaptar la interfaz. |
| PHP | Gestionar la lógica del servidor y las operaciones de la aplicación. |
| MySQL | Almacenar y gestionar la información de la comunidad. |
| JavaScript | Añadir interactividad y mejorar la experiencia de usuario. |
| Apache | Proporcionar el servidor web necesario para ejecutar la aplicación. |

La combinación de estas tecnologías permitirá desarrollar una plataforma web dinámica y conectada con la base de datos de la comunidad de vecinos.

## 4. Diseño y estructura de la plataforma web

La plataforma web tendrá una interfaz sencilla e intuitiva, diseñada para facilitar la navegación y el acceso a los diferentes servicios de la comunidad de vecinos.

La estructura principal estará formada por las siguientes secciones:

1. **Página de inicio:** mostrará información general de la comunidad y los avisos más recientes.
2. **Acceso de usuarios:** permitirá iniciar sesión mediante credenciales personales.
3. **Incidencias:** ofrecerá un apartado para registrar y consultar problemas de las instalaciones comunitarias.
4. **Reservas:** permitirá consultar la disponibilidad y solicitar reservas de las zonas comunes.
5. **Documentación:** permitirá consultar actas, normas y otros documentos autorizados.
6. **Administración:** incluirá herramientas para gestionar usuarios, avisos, incidencias y reservas.

El diseño será adaptable a diferentes tamaños de pantalla para facilitar el acceso desde ordenadores, tabletas y teléfonos móviles.

Además, se establecerán diferentes niveles de acceso para que cada usuario pueda utilizar las funcionalidades correspondientes a su perfil.

## 5. Conexión con la base de datos MySQL

La aplicación web se conectará con la base de datos MySQL mediante PHP, permitiendo gestionar la información de la comunidad de vecinos desde una interfaz web.

La conexión permitirá realizar diferentes operaciones:

1. Consultar los datos de los vecinos y las viviendas.
2. Registrar nuevas incidencias y consultar su estado.
3. Gestionar las reservas de las zonas comunes.
4. Publicar y consultar avisos de la comunidad.
5. Consultar la documentación almacenada en el sistema.

Para establecer la conexión se utilizarán mecanismos seguros que eviten la exposición de las credenciales de acceso a la base de datos.

Además, se utilizarán consultas preparadas para reducir el riesgo de ataques de inyección SQL y se controlarán los permisos de acceso según el perfil de cada usuario.

De esta manera, la aplicación web podrá gestionar la información de forma centralizada y mantener la comunicación con la base de datos.

## 6. Seguridad y control de acceso

La plataforma web contará con diferentes medidas de seguridad para proteger la información de la comunidad de vecinos y evitar accesos no autorizados.

Se establecerán las siguientes medidas:

1. Implementar un sistema de inicio de sesión mediante usuario y contraseña.
2. Almacenar las contraseñas utilizando algoritmos seguros de hash.
3. Establecer diferentes roles de usuario: administrador, presidente y vecino.
4. Limitar el acceso a las funcionalidades según los permisos de cada perfil.
5. Utilizar consultas preparadas para prevenir ataques de inyección SQL.
6. Validar los datos introducidos por los usuarios para evitar información incorrecta o maliciosa.
7. Utilizar conexiones HTTPS para proteger la comunicación entre los usuarios y el servidor.
8. Mantener actualizados los componentes y tecnologías utilizadas en la aplicación.

Estas medidas permitirán mejorar la seguridad de la plataforma y proteger los datos personales y la documentación de la comunidad.

## 7. Pruebas y comprobaciones

Una vez desarrollada la aplicación web, se realizarán diferentes pruebas para comprobar su correcto funcionamiento.

Las principales comprobaciones serán:

1. Verificar que la página web carga correctamente desde el navegador.
2. Comprobar que los usuarios pueden iniciar y cerrar sesión correctamente.
3. Verificar que cada perfil tiene acceso únicamente a las funcionalidades autorizadas.
4. Comprobar que se pueden registrar y consultar incidencias.
5. Verificar que se pueden realizar y consultar reservas de zonas comunes.
6. Comprobar que los avisos y documentos se muestran correctamente.
7. Verificar que la aplicación se comunica correctamente con la base de datos MySQL.
8. Comprobar que los datos introducidos se almacenan y recuperan correctamente.

Los resultados de estas pruebas se documentarán para confirmar que la aplicación web cumple con los requisitos establecidos y responde a las necesidades de la comunidad de vecinos.
