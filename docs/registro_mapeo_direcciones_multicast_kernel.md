# Registro y mapeo de direcciones multicast a nivel del kernel

## Introducción

El registro de las direcciones multicast (`ip maddr`) ocurre antes de que comiencen los procesos de DAD (*Duplicate Address Detection*) y MLD Listener Report, ya que constituyen un prerrequisito indispensable para que ambos protocolos funcionen. Si el adaptador de red no contara con el registro previo en su tabla de filtrado multicast para aceptar tramas dirigidas a estos grupos en hardware, descartaría silenciosamente las respuestas de otros nodos antes de que la pila de red pudiera procesarlas.

Durante la inicialización de la interfaz y la asignación de direcciones unicast, el kernel registra de forma coordinada tanto a nivel de enlace (Capa 2) como a nivel de red (Capa 3) las direcciones MAC multicast en el filtro de la tarjeta de red (NIC) y las direcciones IPv6 multicast base, incluyendo los grupos de todos los nodos (`ff02::1`, `ff01::1`), todos los routers (en caso de nodos configurados con reenvío IPv6 activo, `ff02::2`) y los grupos de nodo solicitado (*Solicited-Node*), preparando el sistema para la operación de los protocolos de descubrimiento y gestión de membresía.

---

## Fundamentos Técnicos y Marco Normativo (RFC)

### 1. Arquitectura de Direccionamiento Multicast IPv6 y Solicited-Node (RFC 4291 y RFC 4861)

De acuerdo con el **RFC 4291** (*IP Version 6 Addressing Architecture*, Sección 2.7), una dirección multicast IPv6 es un identificador para un conjunto de interfaces que generalmente pertenecen a distintos nodos. Su formato estructural se compone de:

* **Prefijo de formato (`11111111` / `ff00::/8`):** Identifica inequívocamente la dirección como multicast.
* **Flags (4 bits):** Definen si la dirección es permanente (`0`) o transitoria (`1`), así como su mecanismo de asignación.
* **Scope (4 bits):** Determina el alcance topológico del grupo (por ejemplo, `1` para *Interface-Local*, `2` para *Link-Local*, `5` para *Site-Local*, `8` para *Organization-Local* y `E` para *Global*).
* **Group ID (112 bits):** Identifica el grupo multicast dentro del alcance especificado.

#### Direcciones Multicast Predefinidas y Solicited-Node
El **RFC 4291** (Sección 2.7.1) y el **RFC 4861** (*Neighbor Discovery for IP version 6*, Sección 4 y 7.2) definen los grupos fundamentales que el kernel gestiona en las interfaces:

1. **Todos los Nodos (*All-Nodes Addresses*):**
   * `ff01::1` (*Interface-Local*): Alcance restringido exclusivamente a la propia interfaz (tráfico interno de loopback).
   * `ff02::1` (*Link-Local*): Alcanza a todos los nodos IPv6 presentes en el enlace local. Todo nodo debe unirse a este grupo al habilitar una interfaz IPv6.
2. **Todos los Routers (*All-Routers Addresses*):**
   * `ff01::2` (*Interface-Local*), `ff02::2` (*Link-Local*) y `ff05::2` (*Site-Local*): Grupos a los que el kernel suscribe una interfaz únicamente cuando el nodo actúa como router (es decir, cuando el reenvío IPv6 o *forwarding* está habilitado).
3. **Dirección Multicast de Nodo Solicitado (*Solicited-Node Multicast Address*):**
   * Definida en el **RFC 4291** (Sección 2.7.1) y utilizada intensivamente por **RFC 4861** (resolución de direcciones mediante *Neighbor Solicitation*) y **RFC 4862** (DAD).
   * Se construye tomando el prefijo fijo de 104 bits **`ff02::1:ff00:0/104`** y concatenando los **24 bits menos significativos (extremo derecho)** de cada dirección unicast o anycast configurada en la interfaz:

$$\text{IPv6}_{\text{Solicited-Node}} = \text{ff02::1:ff}XX:XXXX$$

Este mecanismo reemplaza el tráfico broadcast de IPv4 (ARP), permitiendo que solo aquellos nodos cuyas direcciones compartan los últimos 24 bits procesen las consultas de vecinos o sondas DAD.

---

### 2. Mapeo de Direcciones IPv6 Multicast a Ethernet (RFC 2464 y Actualizaciones)

Para transmitir paquetes IPv6 multicast sobre redes Ethernet (IEEE 802.3), el **RFC 2464** (*Transmission of IPv6 Packets over Ethernet Networks*, Sección 7) establece la regla determinista de mapeo hacia direcciones MAC de 48 bits:

* **Los 16 bits más significativos (dos primeros octetos)** se fijan al valor hexadecimal **`33:33`**.
* **Los 32 bits menos significativos (últimos cuatro octetos)** se copian directamente de los **32 bits de menor orden** de la dirección IPv6 multicast de destino.

$$\text{MAC}_{\text{Multicast}} = \mathbf{33:33}:YY:YY:YY:YY$$

#### Actualizaciones Normativas al RFC 2464
El comportamiento definido originalmente en el **RFC 2464** ha sido complementado y actualizado por estándares posteriores que refinan el funcionamiento de la interfaz y el registro de direcciones:
* **RFC 6085** (*Address Mapping of IPv6 Multicast Packets on Ethernet*): Actualiza el RFC 2464 para aclarar el mapeo cuando las direcciones multicast se construyen utilizando prefijos unicast embebidos (RFC 3306) o direcciones multicast con fuente específica (SSM).
* **RFC 6980** (*Security Implications of IPv6 Fragmentation with IPv6 Neighbor Discovery*): Actualiza el RFC 2464 (junto con el RFC 4861) prohibiendo el uso de fragmentación IPv6 en mensajes de *Neighbor Discovery*, garantizando que las tramas destinadas a grupos *Solicited-Node* se procesen íntegramente en una única trama Ethernet.
* **RFC 8064** (*Recommendation on Stable IPv6 Interface Identifiers*): Actualiza el RFC 2464 respecto a la generación de los *Interface Identifiers* (IID), recomendando métodos estables y opacos (RFC 7217) frente al uso tradicional de EUI-64 derivado de la MAC física.

---

### 3. Direcciones Multicast Basadas en Prefijos Unicast (RFC 3306)

El **RFC 3306** (*Unicast-Prefix-based IPv6 Multicast Addresses*) extiende el esquema del RFC 4291 definiendo un formato estándar para asignar grupos multicast dinámicos o específicos vinculados a un prefijo unicast asignado a la red, sin requerir autoridades centrales de asignación de grupos.

Su estructura de 128 bits incorpora:
* **Prefijo `ff` (8 bits)** y **Flags (4 bits):** Donde el bit `P` (*Prefix flag*, bit 3 de los flags, valor `3` en hexadecimal, por ejemplo `ff3x::/12`) indica que la dirección multicast se basa en un prefijo unicast.
* **Scope (4 bits):** Alcance del grupo multicast.
* **Campo Reservado (8 bits)** y **Plen (8 bits):** Longitud del prefijo unicast embebido (hasta 64 bits).
* **Network Prefix (64 bits):** El prefijo de red unicast del sitio o enlace.
* **Group ID (32 bits):** Identificador único de grupo de 32 bits.

**Impacto en el mapeo de Capa 2 (RFC 3306 + RFC 2464 / RFC 6085):**
Dado que el **Group ID** en el RFC 3306 ocupa exactamente los **32 bits menos significativos** de la dirección IPv6 multicast, al aplicar la regla de mapeo Ethernet (`33:33` + últimos 32 bits), el identificador de grupo de 32 bits se traslada íntegramente a la dirección MAC multicast registrada en el adaptador de red, evitando colisiones de Capa 2 entre distintos grupos asignados bajo el mismo prefijo.

---

## Ciclo de Ejecución en el Kernel y Filtrado en Hardware (NIC)

El orden estricto de operaciones que ejecuta el sistema operativo antes de emitir tráfico en el enlace es el siguiente:

1. **Programación del filtro de hardware (Capa 2):** El controlador de red (*driver*) actualiza la tabla de filtrado multicast del controlador Ethernet (NIC) añadiendo la dirección MAC `33:33:xx:xx:xx:xx`. Sin este paso previo, la tarjeta descartaría en silicio cualquier trama entrante cuya MAC destino no coincidiera con su dirección física *unicast* o con `ff:ff:ff:ff:ff:ff`, sin generar interrupciones hacia la CPU.
2. **Registro en la pila de protocolo (Capa 3):** El kernel incorpora la dirección IPv6 multicast correspondiente en la lista de membresías activas de la interfaz (visible mediante `ip maddr show`).
3. **Emisión de señalización de red:** Una vez garantizada la recepción en hardware y software:
   * Se transmite el mensaje **MLDv2 Listener Report** (RFC 3810) hacia `ff02::16` (`33:33:00:00:00:16`) para informar a switches con *MLD Snooping* (RFC 4541) y routers multicast.
   * Se transmite el mensaje **Neighbor Solicitation (NS)** para **DAD** (RFC 4862) hacia `ff02::1:ffxx:xxxx` (`33:33:ff:xx:xx:xx`) con dirección origen no especificada (`::`). Si otro nodo posee la dirección, responderá con un *Neighbor Advertisement* que será aceptado por el filtro previamente registrado.

---

## Análisis Práctico de la Salida `ip maddr` en Linux

A continuación se analiza la salida real de un host Linux (`PC1`) con interfaz `eth1` operativa, mostrando la correspondencia exacta entre sus direcciones configuradas, los registros de Capa 3 y los filtros de Capa 2:

```text
eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 9500
        inet6 2001:db8:100:0:2405:695b:99f7:f127  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::2b7a:c001:b2ee:e1ec  prefixlen 64  scopeid 0x20<link>
        inet6 2001:db8:100:0:3c2d:6d69:3655:a13a  prefixlen 64  scopeid 0x0<global>
        ether aa:c1:ab:49:95:eb  txqueuelen 0  (Ethernet)

eth1
	link  01:00:5e:00:00:01
	link  33:33:00:00:00:01
	link  33:33:ff:ee:e1:ec
	link  33:33:ff:f7:f1:27
	link  33:33:ff:55:a1:3a
	inet  224.0.0.1
	inet6 ff02::1:ff55:a13a
	inet6 ff02::1:fff7:f127
	inet6 ff02::1:ffee:e1ec
	inet6 ff02::1
	inet6 ff01::1
```

### Tabla de Correlación de Registros del Kernel

| Dirección IPv6 Unicast en `eth1` | Registro Capa 3 (`inet` / `inet6`) | Filtro Hardware Capa 2 (`link`) | Norma / Función Técnica |
| :--- | :--- | :--- | :--- |
| `fe80::2b7a:c001:b2ee:e1ec` *(Link-Local)* | `inet6 ff02::1:ffee:e1ec` | `link 33:33:ff:ee:e1:ec` | **RFC 4291 / 2464:** Grupo *Solicited-Node* derivado de los últimos 24 bits (`ee:e1:ec`). |
| `2001:db8:100:0:2405:695b:99f7:f127` *(Global)* | `inet6 ff02::1:fff7:f127` | `link 33:33:ff:f7:f1:27` | **RFC 4291 / 2464:** Grupo *Solicited-Node* derivado de los últimos 24 bits (`f7:f1:27`). |
| `2001:db8:100:0:3c2d:6d69:3655:a13a` *(Global)* | `inet6 ff02::1:ff55:a13a` | `link 33:33:ff:55:a1:3a` | **RFC 4291 / 2464:** Grupo *Solicited-Node* derivado de los últimos 24 bits (`55:a1:3a`). |
| *(Suscripción obligatoria de interfaz)* | `inet6 ff02::1` | `link 33:33:00:00:00:01` | **RFC 4291:** *All-Nodes Link-Local* (recepción de *Router Advertisements* y NA multicast). |
| *(Suscripción interna de nodo)* | `inet6 ff01::1` | *(Sin registro MAC externo)* | **RFC 4291:** *All-Nodes Interface-Local* (alcance restringido al propio host). |
| *(Compatibilidad IPv4 activa)* | `inet 224.0.0.1` | `link 01:00:5e:00:00:01` | **RFC 1112:** *All-Systems* IPv4 (prefijo MAC `01:00:5e` + últimos 23 bits de `224.0.0.1`). |

### Propiedades Dinámicas del Registro

* **Ciclo de vida dinámico:** Estas entradas se crean y destruyen en tiempo real. Al configurar una nueva dirección unicast o abrir un socket multicast desde una aplicación (por ejemplo, OSPFv3 en `ff02::5` o mDNS en `ff02::fb`), el kernel añade inmediatamente tanto la entrada `inet6` como el filtro `link`. Al eliminar la dirección IP o cerrar el socket, ambos registros se purgan automáticamente y se notifica la baja mediante MLDv2.
* **Diferencia estructural con IPv4:** En IPv4, la asignación de una dirección unicast no genera entradas adicionales en `ip maddr`, ya que la resolución de direcciones (ARP) y la detección de conflictos (ACD, RFC 5227) operan mediante tramas *broadcast* (`ff:ff:ff:ff:ff:ff`). En IPv6, al eliminarse el concepto de broadcast, cada dirección unicast exige su propio registro multicast en hardware para mantener la eficiencia de procesamiento.
