# Solución de Administración de Sistemas Gestores de Bases de Datos (ASGBD)

## 1. Descripción de la solución

La solución propuesta consiste en diseñar e implementar una base de datos centralizada para gestionar la información de la comunidad de vecinos.

La base de datos permitirá almacenar y organizar los datos de los vecinos, viviendas, incidencias, reservas de zonas comunes y documentos comunitarios.

Se utilizará un sistema gestor de bases de datos relacional que permita mantener la información organizada, establecer relaciones entre los diferentes datos y facilitar las consultas desde la plataforma web.

Además, se establecerán medidas de seguridad, control de acceso y copias de seguridad para proteger la información almacenada.

## 2. Diseño e inventario de tablas

La base de datos estará formada por diferentes tablas relacionadas entre sí para organizar correctamente la información de la comunidad de vecinos.

Las tablas principales serán:

| Tabla | Descripción |
|---|---|
| Usuarios | Almacena las cuentas de acceso a la plataforma y sus roles. |
| Viviendas | Contiene los datos identificativos de cada vivienda. |
| Vecinos | Almacena la información básica de los vecinos. |
| Incidencias | Registra los problemas y averías comunicados por los vecinos. |
| Zonas comunes | Contiene información sobre los espacios comunitarios disponibles. |
| Reservas | Registra las reservas realizadas por los vecinos. |
| Documentos | Almacena referencias a actas, normas y otros documentos de la comunidad. |
| Avisos | Guarda los comunicados publicados para los vecinos. |

La información estará organizada mediante relaciones entre las tablas, evitando duplicidades y facilitando la consulta y actualización de los datos.

## 3. Sistema gestor de bases de datos

Para implementar la base de datos de la comunidad de vecinos se utilizará MySQL como sistema gestor de bases de datos relacional.

Se ha elegido MySQL por su facilidad de administración, su compatibilidad con aplicaciones web y su capacidad para gestionar información estructurada mediante tablas relacionadas.

La base de datos se utilizará para almacenar la información de los vecinos, viviendas, incidencias, reservas, zonas comunes, documentos y avisos.

Además, MySQL permitirá realizar consultas, inserciones, modificaciones y eliminaciones de registros, facilitando la gestión de la información desde la plataforma web.

La conexión entre la aplicación web y la base de datos se realizará mediante PHP.

## 4. Relaciones entre tablas

Para mantener la información organizada y evitar duplicidades, las tablas de la base de datos estarán relacionadas mediante claves primarias y claves foráneas.

Las principales relaciones serán:

| Relación | Tipo | Descripción |
|---|---|---|
| Usuarios - Vecinos | 1:1 | Cada vecino tendrá una cuenta de usuario asociada cuando necesite acceder a la plataforma. |
| Viviendas - Vecinos | 1:N | Una vivienda podrá estar asociada a varios vecinos. |
| Vecinos - Incidencias | 1:N | Un vecino podrá registrar diferentes incidencias. |
| Zonas comunes - Reservas | 1:N | Una zona común podrá tener diferentes reservas. |
| Vecinos - Reservas | 1:N | Un vecino podrá realizar diferentes reservas. |
| Usuarios - Avisos | 1:N | Un usuario autorizado podrá publicar diferentes avisos. |

Las claves primarias permitirán identificar cada registro de forma única, mientras que las claves foráneas garantizarán la relación entre las diferentes tablas.

De esta manera, la base de datos permitirá gestionar la información de forma estructurada y mantener la integridad de los datos.

## 5. Seguridad, usuarios y permisos de acceso

Para proteger la información almacenada en la base de datos, se establecerán diferentes medidas de seguridad y control de acceso.

Se definirán distintos roles de usuario según las funciones que desempeñen dentro de la comunidad:

| Rol | Permisos |
|---|---|
| Administrador | Gestionar usuarios, vecinos, viviendas, incidencias, reservas y documentos. |
| Presidente | Consultar información de la comunidad y supervisar incidencias y avisos. |
| Vecino | Consultar avisos y documentos autorizados, registrar incidencias y realizar reservas. |

Además, se aplicarán las siguientes medidas:

1. Utilizar contraseñas seguras para las cuentas de acceso.
2. Limitar los permisos de cada usuario según su función.
3. Evitar el acceso directo de usuarios no autorizados a la base de datos.
4. Proteger las conexiones entre la aplicación web y MySQL.
5. Mantener un control de las operaciones realizadas sobre la información.

Estas medidas permitirán proteger los datos personales de los vecinos y reducir el riesgo de accesos no autorizados.

## 6. Copias de seguridad y recuperación de datos

Para evitar la pérdida de información importante de la comunidad de vecinos, se establecerá un sistema de copias de seguridad periódicas de la base de datos.

Se aplicarán las siguientes medidas:

1. Realizar copias de seguridad completas de la base de datos de forma periódica.
2. Almacenar las copias en una ubicación diferente a la del servidor principal.
3. Limitar el acceso a las copias de seguridad mediante permisos.
4. Comprobar periódicamente que las copias pueden recuperarse correctamente.
5. Establecer un procedimiento de restauración para recuperar la información en caso de pérdida o fallo del sistema.

Estas medidas permitirán mantener la disponibilidad de la información y reducir las consecuencias de posibles incidencias técnicas.

## 7. Pruebas y comprobaciones

Una vez implementada la base de datos, se realizarán diferentes pruebas para comprobar su correcto funcionamiento.

Las pruebas principales serán:

1. Comprobar que todas las tablas se han creado correctamente.
2. Verificar que las relaciones entre tablas funcionan mediante las claves primarias y foráneas.
3. Realizar inserciones de prueba de vecinos, viviendas, incidencias y reservas.
4. Comprobar que las consultas permiten recuperar correctamente la información almacenada.
5. Verificar que se pueden modificar y eliminar registros según los permisos establecidos.
6. Comprobar que los usuarios solo pueden acceder a la información autorizada.
7. Realizar una copia de seguridad y comprobar que puede restaurarse correctamente.

Los resultados de estas pruebas se documentarán para verificar que la base de datos cumple con los requisitos establecidos y está preparada para su integración con la plataforma web de la comunidad de vecinos.
