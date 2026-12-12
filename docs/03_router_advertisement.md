## Punto 3: Detección de Prefijo de Red Anunciado por Router (Router Advertisement - RA)

### 1. Introducción y Conceptos de Multicast Esenciales

Una vez que un host ha configurado y validado su dirección link-local (Puntos 1 y 2), el siguiente paso es descubrir la topología de la red. Para ello, IPv6 utiliza el **Neighbor Discovery Protocol (NDP)**, que se basa en mensajes ICMPv6. 

Antes de describir el intercambio, es fundamental comprender dos direcciones multicast de ámbito de enlace (*link-local scope*) críticas en este proceso:

| Dirección Multicast | Valor Hexadecimal | Descripción | Quiénes la escuchan |
|---------------------|-------------------|-------------|---------------------|
| **All-Nodes** (Todos los nodos) | `FF02::1` | Dirección de difusión local. Equivalente conceptual al broadcast de IPv4, pero optimizado. | **Todos** los nodos IPv6 en el enlace local (hosts y routers). |
| **All-Routers** (Todos los routers) | `FF02::2` | Dirección de difusión exclusiva para routers. | **Solo** los routers IPv6 configurados en el enlace local. |

---

### 2. El Proceso de Intercambio de Mensajes ICMPv6

El descubrimiento de routers y prefijos se realiza mediante un diálogo de dos mensajes ICMPv6:

1. **Router Solicitation (RS) - Tipo ICMPv6 133**:
   - **Origen**: La dirección link-local del host (ya validada por DAD) o `::` si aún no la tiene.
   - **Destino**: `FF02::2` (All-Routers).
   - **Propósito**: El host solicita a los routers locales que envíen inmediatamente un anuncio, en lugar de esperar al próximo intervalo periódico (que puede ser de varios minutos).
2. **Router Advertisement (RA) - Tipo ICMPv6 134**:
   - **Origen**: La dirección link-local del router.
   - **Destino**: `FF02::1` (All-Nodes) en respuesta a un RS, o periódicamente por iniciativa del router.
   - **Propósito**: Anunciar la presencia del router, proporcionar el prefijo de red global y otros parámetros de configuración.

---

### 3. Anatomía del Mensaje RA y sus Banderas (Flags)

El mensaje RA contiene un encabezado con banderas de control y una serie de **Opciones** que transportan la información detallada.

#### A. Banderas del Encabezado RA
Estas banderas indican al host *cómo* debe obtener su configuración de red:

| Bandera | Nombre | Significado cuando es `1` |
|---------|--------|---------------------------|
| **M** | Managed Address Configuration | El host **debe** usar DHCPv6 con estado (Stateful) para obtener su dirección IPv6 Global Unicast. |
| **O** | Other Configuration | El host debe usar DHCPv6 para obtener *otra* información (ej. servidores DNS, dominio de búsqueda), incluso si la dirección IP se obtiene por SLAAC. |
| **H** | Home Agent | El router que envía el anuncio es un Agente de Movilidad IPv6 (Mobile IPv6). |
| **Prf** | Default Router Preference | Indica la preferencia del router como gateway por defecto: High (01), Medium (00) o Low (11). |

#### B. Opciones Críticas en el Payload del RA
El RA no solo lleva banderas en el encabezado, sino opciones estructuradas:

1. **Prefix Information Option (PIO) - Tipo 3**:
   - Contiene el **Prefijo de Red** (ej. `2001:db8:acad:1::/64`) y su tiempo de vida válido/preferido.
   - Incluye la **Bandera A (Autonomous)**: Si `A=1`, autoriza al host a usar este prefijo para autoconfigurar su dirección Global Unicast mediante SLAAC. *(Nota: La generación real de esta dirección se detalla en el Punto 4)*.
2. **MTU Option - Tipo 5**: Indica el MTU recomendado para el enlace.
3. **Source Link-Layer Address (SLLA) - Tipo 1**: La dirección MAC del router.

---

### 4. Configuración del Gateway por Defecto

A diferencia de IPv4, donde el gateway se asigna como un parámetro separado (vía DHCP o estático), en IPv6 **el gateway por defecto se infiere directamente del mensaje RA**:

- **Dirección del Gateway**: Es la **dirección IPv6 de origen** del paquete RA (siempre una dirección link-local del router, ej. `fe80::1`).
- **Validez**: El campo **Router Lifetime** (en el encabezado RA) indica cuántos segundos el host puede considerar a este router como gateway por defecto. 
  - Si `Router Lifetime > 0`: El router es un gateway válido por ese tiempo.
  - Si `Router Lifetime = 0`: El router no debe ser usado como gateway por defecto, aunque pueda seguir anunciando prefijos para SLAAC.

---

### 5. La Opción RDNSS (Recursive DNS Server) - RFC 6106

Históricamente, SLAAC no podía proporcionar servidores DNS, obligando al uso de DHCPv6 (bandera O=1) o configuración manual. El **RFC 6106** (*IPv6 Router Advertisement Options for DNS Configuration*) resolvió esto introduciendo la opción **RDNSS**.

- **Función**: Permite al router anunciar una o más direcciones IPv6 de servidores DNS recursivos directamente dentro del mensaje RA.
- **Estructura de la Opción RDNSS (Tipo 25)**:
  - **Type**: `25`
  - **Length**: Longitud de la opción en unidades de 8 octetos.
  - **Lifetime**: Tiempo en segundos que las direcciones DNS son válidas (0 significa que deben ser eliminadas).
  - **Addresses of IPv6 Recursive DNS Servers**: Lista de una o más direcciones IPv6 (ej. `2001:4860:4860::8888`).

> **Ventaja**: Permite una autoconfiguración verdaderamente *stateless* (sin estado), donde el host obtiene prefijo, gateway y DNS en un solo mensaje, sin necesidad de un servidor DHCPv6.

---

### 6. Ejemplo Práctico de Intercambio de Mensajes

Supongamos un host Linux (del ejemplo anterior) que acaba de validar su link-local `fe80::620e:dcc2:cfac:5f0f` y se conecta a una red con un router Cisco.

#### Paso 1: El Host envía Router Solicitation (RS)
| Capa | Campo | Valor |
|------|-------|-------|
| **L2** | MAC Destino | `33:33:00:00:00:02` (Mapeo de `FF02::2`) |
| **L3** | IPv6 Origen | `fe80::620e:dcc2:cfac:5f0f` |
| **L3** | IPv6 Destino | `FF02::2` (All-Routers) |
| **L4** | ICMPv6 | Tipo `133` (Router Solicitation), Código `0` |
| **Opción** | SLLA | `00:0c:29:90:a3:93` (MAC del host) |

#### Paso 2: El Router responde con Router Advertisement (RA)
| Capa | Campo | Valor |
|------|-------|-------|
| **L2** | MAC Destino | `33:33:00:00:00:01` (Mapeo de `FF02::1`) |
| **L3** | IPv6 Origen | `fe80::250:56ff:fec0:8` (Link-local del router) |
| **L3** | IPv6 Destino | `FF02::1` (All-Nodes) |
| **L4** | ICMPv6 | Tipo `134` (Router Advertisement), Código `0` |
| **Header** | M Flag | `0` (No usar DHCPv6 para direcciones) |
| **Header** | O Flag | `0` (No usar DHCPv6 para otra info) |
| **Header** | Router Lifetime | `1800` segundos (30 minutos como gateway) |
| **Opción 1** | PIO (Tipo 3) | Prefijo: `2001:db8:acad:1::/64`, **A Flag = 1** (Permitir SLAAC), Valid Lifetime: 7200s. |
| **Opción 2** | RDNSS (Tipo 25)| Lifetime: 3600s, DNS Server: `2001:4860:4860::8888` (Google DNS IPv6) |

#### Resultado en el Host:
1. El host registra `fe80::250:56ff:fec0:8` como su **Gateway por Defecto** (válido por 1800s).
2. El host almacena `2001:4860:4860::8888` como su **Servidor DNS** (gracias al RFC 6106).
3. El host toma el prefijo `2001:db8:acad:1::/64` y, dado que la **Bandera A = 1**, procede a generar su dirección Global Unicast (proceso que se detalla en el Punto 4).

---

### 7. Referencias RFC Actualizadas

| RFC | Título | Relevancia |
|-----|--------|------------|
| **RFC 4861** | Neighbor Discovery for IP version 6 (NDP) | Define los mensajes RS (Tipo 133) y RA (Tipo 134), las banderas M, O, H, Prf y la opción PIO. |
| **RFC 4862** | IPv6 Stateless Address Autoconfiguration | Define el uso de la bandera A (Autonomous) dentro de la opción PIO para autorizar SLAAC. |
| **RFC 6106** | IPv6 Router Advertisement Options for DNS Configuration | **Primaria para RDNSS**. Define la opción Tipo 25 para anunciar servidores DNS en mensajes RA. |
| **RFC 4291** | IP Version 6 Addressing Architecture | Define las direcciones multicast `FF02::1` (All-Nodes) y `FF02::2` (All-Routers). |

---

### 8. Resumen Ejecutivo del Punto 3

- El descubrimiento de red se basa en el intercambio de mensajes ICMPv6: **RS (Tipo 133)** del host y **RA (Tipo 134)** del router, dirigidos a las multicast **All-Routers (`FF02::2`)** y **All-Nodes (`FF02::1`)** respectivamente.
- Las banderas **M** y **O** en el RA dictan si se debe usar DHCPv6. La bandera **A** (dentro de la opción PIO) autoriza la autoconfiguración sin estado (SLAAC).
- El **Gateway por Defecto** se configura implícitamente usando la dirección IPv6 de origen del mensaje RA.
- Gracias al **RFC 6106**, la opción **RDNSS** permite anunciar servidores DNS directamente en el RA, eliminando la dependencia de DHCPv6 para esta función y completando la autoconfiguración *stateless*.