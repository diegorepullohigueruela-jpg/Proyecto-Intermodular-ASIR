# Solución de Servicios de Red e Internet (RED)

## 1. Descripción de la solución

La solución propuesta consiste en diseñar una infraestructura de red local para la comunidad de vecinos que permita conectar los equipos informáticos y facilitar la comunicación entre los diferentes dispositivos.

La red proporcionará conectividad a los ordenadores utilizados por el administrador y el presidente, así como a los dispositivos necesarios para el funcionamiento de los servicios digitales de la comunidad.

Se establecerá una configuración de red organizada, con direccionamiento IP, acceso a Internet y servicios básicos de red.

Además, se tendrán en cuenta aspectos relacionados con la seguridad, la disponibilidad y el mantenimiento de la infraestructura.

## 2. Topología e inventario de red

La infraestructura de red de la comunidad utilizará una topología en estrella, en la que los diferentes dispositivos estarán conectados a un switch central.

El router permitirá proporcionar acceso a Internet y gestionar la comunicación entre la red local y el exterior.

Los dispositivos principales serán:

| Dispositivo | Identificador | Función |
|---|---|---|
| Router | R-01 | Proporcionar acceso a Internet y gestionar la red local. |
| Switch | SW-01 | Interconectar los dispositivos de la red. |
| Ordenador del administrador | PC-01 | Acceder a la plataforma web y gestionar la comunidad. |
| Ordenador del presidente | PC-02 | Consultar información y supervisar la comunidad. |

Los dos ordenadores estarán conectados al switch mediante cables Ethernet, mientras que el switch estará conectado al router.

Esta distribución permitirá centralizar las conexiones y facilitar la administración de la infraestructura de red.

## 3. Direccionamiento IP

La red local utilizará el rango de direcciones IP `192.168.1.0/24`, que permitirá identificar y comunicar los diferentes dispositivos conectados.

La configuración inicial será la siguiente:

| Dispositivo | Dirección IP |
|---|---|
| Router (R-01) | 192.168.1.1 |
| Switch (SW-01) | 192.168.1.2 |
| PC-01 (Administrador) | 192.168.1.10 |
| PC-02 (Presidente) | 192.168.1.11 |

La máscara de subred será `255.255.255.0` y la puerta de enlace predeterminada será `192.168.1.1`.

Se utilizarán direcciones IP estáticas para los dispositivos principales, facilitando su identificación y administración dentro de la red.

Esta configuración permitirá mantener una estructura organizada y garantizar la comunicación entre los equipos.

## 4. Servicios de red DHCP y DNS

Para facilitar la administración de la red local, se utilizarán los servicios DHCP y DNS.

**Servicio DHCP**

El servicio DHCP permitirá asignar automáticamente direcciones IP a los dispositivos que se conecten a la red.

Se reservarán las direcciones estáticas de los dispositivos principales y se establecerá un rango DHCP para otros dispositivos, como teléfonos móviles o equipos adicionales.

El rango inicial de asignación será `192.168.1.100` a `192.168.1.200`.

**Servicio DNS**

El servicio DNS permitirá resolver nombres de dominio y facilitar el acceso a los servicios de Internet.

Se utilizará el servicio DNS del router o los servidores DNS configurados por el proveedor de Internet.

Estos servicios permitirán simplificar la configuración de los dispositivos y facilitar la comunicación dentro de la infraestructura de red.

## 5. Conexión a Internet y conectividad entre dispositivos

El router R-01 será el encargado de proporcionar acceso a Internet a los dispositivos conectados a la red local de la comunidad.

Los equipos PC-01 y PC-02 podrán acceder a Internet para utilizar la plataforma web, consultar documentación y realizar las tareas administrativas correspondientes.

La comunicación entre los dispositivos se realizará mediante el switch SW-01, que permitirá interconectar los equipos dentro de la misma red local.

Se realizarán las siguientes comprobaciones:

1. Verificar que ambos ordenadores tienen conexión con el router.
2. Comprobar la comunicación entre PC-01 y PC-02.
3. Verificar que los equipos pueden acceder a Internet.
4. Comprobar que la resolución DNS funciona correctamente.
5. Verificar que los servicios de red permiten el acceso a la plataforma web.

Estas comprobaciones permitirán confirmar que la infraestructura de red funciona correctamente y proporciona conectividad a los equipos de la comunidad.

## 6. Seguridad de la infraestructura de red

Para proteger la infraestructura de red de la comunidad de vecinos, se establecerán diferentes medidas de seguridad destinadas a evitar accesos no autorizados y proteger los dispositivos conectados.

Las medidas principales serán:

1. Configurar una contraseña segura para acceder a la administración del router.
2. Utilizar cifrado WPA2 o WPA3 en la red Wi-Fi.
3. Mantener actualizado el firmware del router.
4. Desactivar los servicios y puertos que no sean necesarios.
5. Configurar el firewall del router para controlar las conexiones de red.
6. Establecer contraseñas seguras para los dispositivos y servicios de red.
7. Limitar el acceso a la red a los dispositivos autorizados.

Estas medidas permitirán mejorar la protección de la red local y reducir los riesgos relacionados con posibles ataques o accesos no autorizados.

## 7. Pruebas y comprobaciones de la infraestructura de red

Una vez configurada la infraestructura de red, se realizarán diferentes pruebas para comprobar su correcto funcionamiento.

Las principales comprobaciones serán:

1. Verificar que el router y el switch funcionan correctamente.
2. Comprobar que PC-01 y PC-02 tienen las direcciones IP correspondientes.
3. Verificar la comunicación entre ambos ordenadores mediante el comando `ping`.
4. Comprobar la comunicación con el router.
5. Verificar que los dispositivos pueden acceder a Internet.
6. Comprobar que el servicio DHCP asigna correctamente las direcciones IP.
7. Verificar que la resolución de nombres DNS funciona correctamente.
8. Comprobar que las medidas de seguridad de la red están configuradas adecuadamente.

Los resultados de estas pruebas se documentarán para confirmar que la infraestructura de red cumple con los requisitos establecidos y permite la comunicación entre los dispositivos de la comunidad.
