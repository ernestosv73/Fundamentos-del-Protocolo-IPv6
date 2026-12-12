# Proceso de autoconfiguración de Direcciones IPv6
## Punto 1: Configuración de la Dirección Link-Local

| Campo | Valor |
|-------|-------|
| **Módulo** | Fundamentos del Protocolo IPv6 |
| **Tema** | Autoconfiguración de Direcciones Link-Local |
| **Nivel** | Académico / Profesional |
| **Estándares base** | RFC 4291, RFC 4862, RFC 4861, RFC 8981, RFC 7217, RFC 3972 |

---

### Tabla de Contenidos
1. [Introducción](#1-introducción)
2. [Secuencia de Pasos para la Autoconfiguración](#2-secuencia-de-pasos-para-la-autoconfiguración)
3. [Formación del Identificador de Interfaz (IID)](#3-formación-del-identificador-de-interfaz-iid)
4. [El Concepto de Zone ID (Scope ID)]#4-el-concepto-de-zone-id-scope-id)
5. [Referencias RFC](#5-referencias-rfc)
6. [Análisis de los Ejemplos Solicitados](#6-análisis-de-los-ejemplos-solicitados)

---

### 1. Introducción
La dirección **link-local** es el primer paso fundamental en la pila IPv6. Es **obligatoria** para cada interfaz habilitada para IPv6 y es el requisito previo para cualquier otro proceso de autoconfiguración (como SLAAC o DHCPv6) y para el funcionamiento del protocolo de Descubrimiento de Vecinos (NDP).

---

### 2. Secuencia de Pasos para la Autoconfiguración Link-Local
El proceso sigue un flujo estricto definido por los estándares de IPv6:

1. **Inicialización de la Interfaz**: El sistema operativo detecta que la interfaz de red se ha activado (UP) y tiene soporte para IPv6.
2. **Generación del Identificador de Interfaz (IID)**: El sistema genera un identificador único de 64 bits para esa interfaz específica (el método de generación se detalla más abajo).
3. **Ensamblaje de la Dirección Tentativa**: Se combina el prefijo link-local estándar (`fe80::/10`, que en la práctica se representa como los primeros 64 bits `fe80:0000:0000:0000`) con el IID de 64 bits, formando una dirección *tentativa* (ej. `fe80::[IID]`).
4. **Detección de Direcciones Duplicadas (DAD - Duplicate Address Detection)**: Antes de asignar la dirección, el host envía un mensaje *Neighbor Solicitation* (NS) a la dirección de nodo solicitado (Solicited-Node) correspondiente a la dirección tentativa. Si no recibe un *Neighbor Advertisement* (NA) de respuesta en un tiempo determinado, la dirección se considera única. *(Nota: Este proceso se profundizará en el Punto 2, pero es un paso inherente e ineludible de esta fase).*
5. **Asignación Final**: Si el DAD es exitoso, la dirección deja de ser "tentativa" y se convierte en una dirección link-local válida y operativa en la interfaz.

---

### 3. Formación del Identificador de Interfaz (IID)
La dirección link-local tiene la estructura: `fe80::` + `0000:0000:0000` (54 bits en cero) + `IID` (64 bits).  
El IID es la parte crítica que identifica al host en ese enlace local. Históricamente y en la actualidad, existen varios métodos para generarlo:

#### A. EUI-64 (Extended Unique Identifier, 64 bits) - *RFC 4291*
Es el método original y determinista. Se deriva directamente de la dirección MAC (48 bits) de la interfaz:
1. Se toma la dirección MAC (ej. `00:11:22:33:44:55`).
2. Se divide en dos mitades de 24 bits: `00:11:22` y `33:44:55`.
3. Se inserta el valor hexadecimal `FF:FE` en el medio: `00:11:22:FF:FE:33:44:55`.
4. **Inversión del bit U/L (Universal/Local)**: Se invierte el séptimo bit (el segundo bit menos significativo) del primer byte. Esto indica que la dirección es de ámbito universal (modificada localmente). Por ejemplo, si el primer byte es `00` (`00000000` en binario), al invertir el 7º bit se convierte en `02` (`00000010`).
   - *Resultado EUI-64*: `0211:22FF:FE33:4455`.
   - **Estado actual**: Aunque sigue siendo válido, su uso como predeterminado está **deprecated (obsoleto)** en la mayoría de los sistemas operativos modernos debido a graves problemas de privacidad y rastreo (permite correlacionar la actividad de un dispositivo en diferentes redes a través de su MAC).

#### B. Pseudo-aleatorio / Extensiones de Privacidad - *RFC 4941 (actualizado por RFC 8981)*
Para mitigar el rastreo, los sistemas operativos modernos generan un IID de 64 bits de forma aleatoria o pseudo-aleatoria. Este valor cambia con el tiempo (direcciones temporales) o se mantiene estable por red pero sin relación con la MAC. Es el método predeterminado en Windows, macOS y la mayoría de las distribuciones Linux modernas.

#### C. Identificadores de Privacidad Estable (Stable Privacy) - *RFC 7217*
Una evolución del método pseudo-aleatorio. Genera un IID que es *opaco semánticamente* (no revela la MAC), pero que es **estable** para una red específica (se calcula usando un hash criptográfico que combina la MAC, el prefijo de la red y una clave secreta del sistema). Evita el rastreo entre redes, pero mantiene la dirección constante en la misma red para no romper aplicaciones que dependen de la estabilidad de la IP.

#### D. Direcciones Criptográficamente Generadas (CGA) - *RFC 3972*
Es un método avanzado donde el IID se genera calculando un hash criptográfico (SHA-1) de una clave pública y otros parámetros. El propósito no es solo la privacidad, sino probar la posesión de la clave privada correspondiente, vinculando firmemente la dirección IPv6 a una identidad criptográfica (usado principalmente en SEcure Neighbor Discovery - SEND).

---

### 4. El Concepto de Zone ID (Scope ID)
Las direcciones link-local (`fe80::/10`) **no son enrutables** y solo tienen significado en el enlace físico (o dominio de broadcast) al que está conectada la interfaz. Si un equipo tiene múltiples interfaces (ej. Wi-Fi, Ethernet, VPN), todas tendrán una dirección que comienza con `fe80::`. 

Para resolver esta ambigüedad a nivel del sistema operativo, Windows y macOS (y Linux) utilizan un **Zone ID** (o Scope ID). Se representa añadiendo un signo de porcentaje (`%`) seguido de un identificador al final de la dirección:

- **Windows**: Usa el *Índice de Interfaz* (Interface Index), un número entero asignado por el sistema (ej. `%11`, `%15`). Se puede ver con el comando `netsh interface ipv6 show interfaces`.
- **macOS / Linux**: Usan preferentemente el *Nombre de la Interfaz* (ej. `%en0`, `%eth0`, `%wlan0`), aunque también aceptan el índice numérico.

> ⚠️ **Importante**: El Zone ID es una construcción **exclusiva del sistema operativo local**. **Nunca** se incluye en los encabezados de los paquetes IPv6 que viajan por la red.

---

### 5. Referencias RFC (Estándares Actualizados)

| RFC | Título | Relevancia |
|-----|--------|------------|
| **RFC 4291** | IP Version 6 Addressing Architecture | Define el formato `fe80::/10` y EUI-64. |
| **RFC 4862** | IPv6 Stateless Address Autoconfiguration (SLAAC) | Define el proceso de DAD y asignación. |
| **RFC 4861** | Neighbor Discovery for IP version 6 | Define los mensajes NS/NA usados en DAD. |
| **RFC 8981** | Temporary Extensions to SLAAC | Actualiza y reemplaza al RFC 4941 sobre extensiones de privacidad. |
| **RFC 7217** | Semantically Opaque Interface Identifiers | Método moderno de privacidad estable. |
| **RFC 3972** | Cryptographically Generated Addresses (CGA) | Define direcciones generadas criptográficamente. |

---

### 6. Análisis de los Ejemplos Solicitados
Es crucial notar que **ninguno de los dos ejemplos proporcionados utiliza el formato EUI-64 clásico**. Esto es una excelente oportunidad para demostrar comprensión profunda: los sistemas operativos modernos han desactivado EUI-64 por defecto en favor de métodos de privacidad.

#### Ejemplo 1: Windows con MAC `B0-35-9F-08-E1-48`
- **Dirección resultante**: `fe80::4c75:ff36:5044:23c7%11`
- **Análisis**: Si se usara EUI-64, la dirección sería `fe80::b235:9fff:fe08:e148` (invirtiendo el 7º bit de `B0` a `B2` e insertando `ff:fe`). La dirección `4c75:ff36:5044:23c7` es claramente un valor pseudo-aleatorio.
- **Proceso de autoconfiguración**: Windows (desde Vista, y reforzado en 10/11) genera por defecto un IID aleatorio conforme al **RFC 8981** (Extensiones de Privacidad) para la dirección link-local, con el fin de evitar que la dirección MAC del dispositivo sea expuesta y rastreada en la red local. El sufijo **`%11`** es el Zone ID, indicando que esta dirección está asociada al adaptador de red que el sistema operativo ha catalogado internamente con el "Índice de Interfaz" número 11.

#### Ejemplo 2: Linux con MAC `00:0c:29:90:a3:93`
- **Dirección resultante**: `fe80::620e:dcc2:cfac:5f0f/64`
- **Análisis**: Si se usara EUI-64, la dirección sería `fe80::020c:29ff:fe90:a393` (invirtiendo el 7º bit de `00` a `02` e insertando `ff:fe`). La dirección `620e:dcc2:cfac:5f0f` no guarda relación matemática directa con la MAC.
- **Proceso de autoconfiguración**: Las distribuciones Linux modernas (especialmente las que usan `systemd`, como Ubuntu, Debian o RHEL) implementan por defecto el estándar **RFC 7217** (Identificadores de Interfaz Semánticamente Opacos) o extensiones de privacidad (**RFC 8981**) para las direcciones link-local. El sistema toma la MAC, el nombre de la interfaz y una clave secreta del kernel, y aplica una función hash (como SIPHash) para generar un IID que parece aleatorio (`620e:dcc2...`), pero que se mantendrá estable en esa red específica. La notación **`/64`** indica explícitamente la longitud del prefijo de la subred, que es el estándar obligatorio para redes de acceso en IPv6.