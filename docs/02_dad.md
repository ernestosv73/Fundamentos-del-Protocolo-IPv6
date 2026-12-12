## Punto 2: Comprobación de Direcciones Duplicadas (DAD)

### 1. Introducción: Una Innovación Nativa de IPv6

El proceso de **Detección de Direcciones Duplicadas (DAD - Duplicate Address Detection)** es un mecanismo fundamental y **nativo del protocolo IPv6**. A diferencia de IPv4, donde la prevención de conflictos de IP se delega a mecanismos posteriores y no estandarizados de forma estricta (como el *Gratuitous ARP*, definido en el RFC 5227, que es esencialmente un "parche" sobre ARP y propenso a fallos en redes con tormentas de broadcast o dispositivos que no responden), el DAD en IPv6 es **obligatorio**, robusto y está profundamente integrado en el protocolo de Descubrimiento de Vecinos (NDP). 

Ningún host IPv6 debe asignar una dirección a una interfaz antes de haber completado exitosamente el proceso de DAD para esa dirección.

---

### 2. Conceptos Clave del Proceso DAD

Para comprender el DAD, es imperativo dominar dos conceptos de direccionamiento IPv6 que se utilizan exclusivamente durante esta fase:

#### A. Dirección de Origen No Especificada (`::`)
- **Definición**: Es una dirección IPv6 compuesta por 128 bits en cero (`0000:0000:0000:0000:0000:0000:0000:0000`), representada abreviadamente como `::`.
- **Propósito en DAD**: Durante la comprobación, la dirección candidata *aún no es válida*. Por lo tanto, el protocolo prohíbe usarla como dirección de origen en los paquetes de prueba. El host utiliza la dirección no especificada (`::`) como origen para indicar: *"Soy un nodo que aún no tiene una identidad de red confirmada en este enlace, pero necesito saber si esta dirección está libre"*.

#### B. Dirección Multicast de Nodo Solicitado (Solicited-Node Multicast Address)
- **Definición**: Es una dirección multicast de ámbito de enlace (*link-local scope*) diseñada para optimizar las consultas de vecindad, evitando el broadcast masivo de IPv4.
- **Estructura**: Se forma concatenando un prefijo multicast fijo con los **24 bits menos significativos** (los últimos 6 caracteres hexadecimales) de la dirección IPv6 candidata.
  - **Prefijo fijo**: `FF02::1:FF00:0000/104`
  - **Sufijo variable**: Últimos 24 bits de la dirección candidata.
- **Fórmula**: `FF02::1:FF[XX:XXXX]`
- **Propósito en DAD**: En lugar de preguntar a *toda* la red (broadcast), el host pregunta de forma dirigida y eficiente solo a los nodos que podrían tener una dirección que coincida con esos últimos 24 bits, reduciendo drásticamente la interrupción en la red.

---

### 3. Máquina de Estados: De "Tentativa" a "Válida"

El ciclo de vida de una dirección durante la autoconfiguración sigue una máquina de estados estricta definida por el RFC 4862:

1. **Estado Tentativo (Tentative)**: 
   - La dirección se ha ensamblado (ej. `fe80::IID`) pero **no puede ser utilizada** para comunicaciones unicast normales. Solo puede participar en mensajes DAD.
2. **Ejecución de la Prueba**: 
   - El host envía uno o más mensajes **Neighbor Solicitation (NS)** (Tipo ICMPv6 135).
   - **Origen**: `::` (No especificada).
   - **Destino**: Dirección Multicast de Nodo Solicitado correspondiente.
   - **Payload (Target Address)**: La dirección candidata completa.
3. **Evaluación de Respuesta**:
   - **Escenario A (Éxito)**: No se recibe ningún mensaje *Neighbor Advertisement (NA)* en respuesta dentro del tiempo `RetransTimer` (generalmente 1 segundo). Se asume que la dirección es única.
   - **Escenario B (Fallo)**: Se recibe un *Neighbor Advertisement* indicando que otro nodo ya está usando esa dirección.
4. **Transición Final**:
   - Si hay **Éxito** → La dirección pasa al estado **Preferred (Preferida/Válida)** y está lista para su uso.
   - Si hay **Fallo** → La dirección se marca como **Duplicada (Duplicate)**. El sistema operativo no la asignará y, dependiendo de la implementación, puede desactivar la interfaz IPv6 o generar un nuevo IID (en el caso de métodos pseudo-aleatorios) para reintentar el proceso.

---

### 4. Ejemplo Práctico Detallado del Proceso DAD

Tomemos el ejemplo del host Linux del punto anterior, que ha generado la dirección link-local candidata: **`fe80::620e:dcc2:cfac:5f0f`**.

#### Paso 1: Cálculo de la Dirección de Destino (Multicast de Nodo Solicitado)
1. Tomamos la dirección candidata: `fe80:0000:0000:0000:620e:dcc2:cfac:5f0f`
2. Extraemos los últimos 24 bits (últimos 6 dígitos hexadecimales): **`ac:5f:0f`**
3. Los concatenamos al prefijo `FF02::1:FF`:
   - **Dirección Multicast de Destino**: `FF02::1:FFAC:5F0F`

#### Paso 2: Flujo de Paquetes (Captura conceptual)

**Paquete 1: Neighbor Solicitation (NS) - Enviado por el host**
| Campo | Valor | Explicación |
|-------|-------|-------------|
| **Capa 2 (Ethernet)** | Origen: `00:0c:29:90:a3:93` <br> Destino: `33:33:FF:AC:5F:0F` | El destino MAC es el mapeo directo de la dirección multicast IPv6 (`33:33` + últimos 32 bits). |
| **Capa 3 (IPv6)** | Origen: `::` <br> Destino: `FF02::1:FFAC:5F0F` | Se usa la dirección no especificada como origen, como exige el estándar DAD. |
| **Capa 4 (ICMPv6)** | Tipo: `135` (Neighbor Solicitation) <br> Código: `0` | Mensaje de solicitud de vecindad. |
| **Payload ICMPv6** | Target Address: `fe80::620e:dcc2:cfac:5f0f` | La dirección que el host quiere validar. |

**Espera**: El host espera un tiempo `RetransTimer` (por defecto, 1 segundo).

**Paquete 2: (Ausente)**
- Ningún otro dispositivo en el enlace local responde con un mensaje *Neighbor Advertisement* (Tipo ICMPv6 136). Esto confirma que nadie "posee" esa dirección.

#### Paso 3: Resolución de Estado
- Al expirar el temporizador sin recibir un NA, el sistema operativo Linux cambia el estado de la dirección `fe80::620e:dcc2:cfac:5f0f` de **Tentative** a **Preferred**.
- La interfaz ahora puede usar esta dirección como origen para enviar mensajes *Router Solicitation (RS)* y continuar con la autoconfiguración de direcciones globales (Punto 3 y 4).

> **Nota de diagnóstico**: En Linux, puedes observar el estado "tentative" ejecutando `ip -6 addr show` inmediatamente después de activar la interfaz. Verás la palabra `tentative` junto a la dirección hasta que el DAD se complete (lo cual ocurre en milisegundos).

---

### 5. Referencias RFC Actualizadas

| RFC | Título | Relevancia para DAD |
|-----|--------|---------------------|
| **RFC 4862** | IPv6 Stateless Address Autoconfiguration | **Primaria**. Define el algoritmo DAD, el uso de la dirección `::` y la máquina de estados (Tentative → Preferred). |
| **RFC 4861** | Neighbor Discovery for IP version 6 (NDP) | Define el formato y comportamiento de los mensajes ICMPv6 Tipo 135 (NS) y 136 (NA) utilizados en la prueba. |
| **RFC 4291** | IP Version 6 Addressing Architecture | Define la dirección no especificada (`::`) y la estructura de la dirección Multicast de Nodo Solicitado (`FF02::1:FF00:0000/104`). |

---

### 6. Resumen Ejecutivo del Punto 2

- El **DAD** es un proceso obligatorio y nativo de IPv6, superior al *Gratuitous ARP* de IPv4.
- Utiliza la dirección **no especificada (`::`)** como origen porque la dirección aún no es legalmente propiedad del host.
- Utiliza la dirección **Multicast de Nodo Solicitado** (`FF02::1:FFXX:XXXX`) para minimizar el tráfico de red, consultando solo a los nodos relevantes.
- La dirección permanece en estado **Tentativa** hasta que se confirma la ausencia de respuestas *Neighbor Advertisement*, momento en el que transita al estado **Preferida/Válida**.