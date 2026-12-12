## Punto 4: Autoconfiguración de Direcciones IPv6 Global Unicast sin Estado (SLAAC)

### 1. Conexión con el Proceso Anterior y Generación de la Dirección

Como se describió en el **Punto 3**, el host recibe un mensaje **Router Advertisement (RA)** que contiene una *Prefix Information Option (PIO)*. Si la **Bandera A (Autonomous)** de esta opción está establecida en `1`, el host está autorizado a realizar la **Autoconfiguración de Direcciones sin Estado (SLAAC - Stateless Address Autoconfiguration)**.

El proceso de generación es directo:
1. El host toma el **Prefijo de Red** anunciado en el RA (ej. `2001:db8:acad:1::/64`).
2. Genera un **Identificador de Interfaz (IID)** de 64 bits (utilizando los métodos descritos en el Punto 1: EUI-64, Stable Privacy o Pseudo-aleatorio).
3. Concatena el prefijo y el IID para formar la dirección Global Unicast Address (GUA) tentativa: `2001:db8:acad:1::[IID]`.
4. **Ejecución de DAD:** Antes de utilizar esta nueva dirección GUA, el host **repite el proceso de Detección de Direcciones Duplicadas (DAD)** descrito en el Punto 2, utilizando la nueva dirección GUA como *Target Address* en el mensaje Neighbor Solicitation. *(No se detalla el proceso de DAD aquí, ya que es idéntico al mecanismo validado para la dirección link-local).*

---

### 2. El Paradigma de Múltiples Direcciones en IPv6

A diferencia de IPv4, donde una interfaz de red típicamente posee una única dirección IP (y quizás una dirección de alias como caso excepcional), en IPv6 **es una característica nativa y esperada que una sola interfaz tenga múltiples direcciones IPv6 simultáneamente**. 

Un host IPv6 moderno en una interfaz activa tendrá, como mínimo:
- Una dirección **Link-Local** (obligatoria).
- Una o más direcciones **Global Unicast** (públicas).
- Una o más direcciones **Temporales** (para privacidad de salida).
- Opcionalmente, direcciones **Unique Local (ULA)** o de multidifusión unidas al grupo.

Esto no es un "parche", sino un diseño fundamental que permite separar la identidad del dispositivo (para escuchar conexiones) de su identidad de navegación (para iniciar conexiones).

---

### 3. Tipos de Direcciones Globales: Temporales vs. Stable Privacy

Para mitigar el rastreo de usuarios a través de la red (ya que un IID fijo permitiría correlacionar la actividad de un dispositivo en diferentes redes), se han desarrollado dos mecanismos complementarios que coexisten en los sistemas operativos modernos:

#### A. Direcciones Temporales (Privacy Extensions) - *RFC 8981*
- **Concepto:** El sistema operativo genera un IID de 64 bits de forma **pseudo-aleatoria** que cambia periódicamente (por defecto, cada 24 horas o al reiniciar).
- **Uso:** Estas direcciones se utilizan **exclusivamente para conexiones salientes** (outbound). Cuando el host inicia una conexión a un servidor web, usa la dirección temporal como origen.
- **Comportamiento:** El sistema operativo crea una nueva dirección temporal antes de que la anterior expire, permitiendo que las conexiones existentes terminen limpiamente mientras el nuevo tráfico usa la nueva identidad.

#### B. Direcciones de Privacidad Estable (Stable Privacy) - *RFC 7217*
- **Concepto:** El IID se genera mediante una función hash criptográfica (como SIPHash) que combina: la dirección MAC, el prefijo de la red actual y una clave secreta del sistema operativo.
- **Uso:** Se utiliza como la dirección **pública principal** de la interfaz. Es la dirección que el host "anuncia" y en la que **escucha conexiones entrantes** (inbound).
- **Ventaja:** Es **opaca** (no revela la MAC, protegiendo la privacidad frente a observadores locales), pero es **estable** dentro de la misma red (el hash siempre dará el mismo resultado para el mismo prefijo y clave). Esto evita que se rompan reglas de firewall o configuraciones de servidores que dependen de una IP fija, sin sacrificar la privacidad al cambiar de red (en una red nueva, el prefijo cambia, por lo que el hash y la dirección también cambian).

> **Resumen de uso:** Un host usa su dirección *Stable Privacy* (o EUI-64) para que otros puedan encontrarlo y enviarle datos, y usa su dirección *Temporal* para navegar por internet sin ser rastreado.

---

### 4. Comparativa: Link-Local vs. Global Unicast

| Característica | Dirección Link-Local | Dirección Global Unicast (GUA) |
| :--- | :--- | :--- |
| **Prefijo** | `fe80::/10` (Siempre) | `2000::/3` (Asignado por el proveedor de internet / RIR) |
| **Alcance (Scope)** | Enlace local (Link-Local). Solo el segmento de red físico/L2. | Global. Enrutable a través de toda Internet. |
| **Enrutamiento** | **Nunca** es enrutada por los routers. Los routers descartan paquetes con origen/destino link-local. | **Sí** es enrutada. Los routers reenvían estos paquetes hacia Internet u otras subredes. |
| **Funcionalidad Principal** | Descubrimiento de vecinos (NDP), DAD, comunicación con el router por defecto, protocolos de enrutamiento (OSPFv3). | Comunicación de usuario final, navegación web, servicios de red, tráfico de datos a través de Internet. |
| **Cantidad por Interfaz** | Exactamente **una** (obligatoria). | **Múltiples** simultáneamente (pública, temporal, ULA, etc.). |
| **Dependencia de DHCP/RA** | **Ninguna**. Se autoconfigura localmente al activar la interfaz. | **Dependiente**. Requiere recibir un prefijo válido mediante RA (SLAAC) o DHCPv6. |

---

### 5. Ejemplo Práctico de Autoconfiguración SLAAC

**Escenario:** Un host Linux recibe el mensaje RA del Punto 3, que anuncia el prefijo `2001:db8:acad:1::/64` con la Bandera A=1. El host tiene habilitadas las extensiones de privacidad (RFC 8981) y Stable Privacy (RFC 7217).

#### Paso 1: Generación de Direcciones
El sistema operativo genera dos IIDs distintos para el mismo prefijo:
1. **IID Estable (RFC 7217):** Hash(MAC + Prefijo + Clave) → `2a3b:4c5d:6e7f:8a9b`
2. **IID Temporal (RFC 8981):** Aleatorio → `f8e7:d6c5:b4a3:9281`

#### Paso 2: Ensamblaje y DAD
- Dirección GUA Principal tentativa: `2001:db8:acad:1:2a3b:4c5d:6e7f:8a9b`
- Dirección GUA Temporal tentativa: `2001:db8:acad:1:f8e7:d6c5:b4a3:9281`
- *Ambas pasan por el proceso DAD (ICMPv6 Tipo 135) de forma independiente.*

#### Paso 3: Resultado Final en el Sistema Operativo
Al ejecutar el comando `ip -6 addr show dev eth0`, el administrador observa el siguiente estado, demostrando la coexistencia de múltiples direcciones:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP qlen 1000
    inet6 fe80::620e:dcc2:cfac:5f0f/64 scope link 
       valid_lft forever preferred_lft forever
    inet6 2001:db8:acad:1:2a3b:4c5d:6e7f:8a9b/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 2591950sec preferred_lft 604750sec
    inet6 2001:db8:acad:1:f8e7:d6c5:b4a3:9281/64 scope global temporary dynamic 
       valid_lft 86399sec preferred_lft 86399sec