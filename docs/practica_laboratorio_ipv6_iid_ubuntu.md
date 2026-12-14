# Práctica de Laboratorio: Auditoría de Métodos de Autogeneración de Direcciones IPv6 en Ubuntu Linux

## Objetivo
Determinar qué estándares IETF (SLAAC, EUI-64, RFC 7217, RFC 4941/8981) utiliza una interfaz inalámbrica en Ubuntu Linux para generar sus Identificadores de Interfaz (IID) y direcciones IPv6, correlacionando la configuración del kernel, el gestor de red (`NetworkManager`) y el estado operativo de la interfaz.

## Entorno de Referencia
* **Sistema Operativo:** Ubuntu 22.04.5 LTS
* **Interfaz de red:** `wlp2s0` (Wi-Fi)
* **Gestor de red:** NetworkManager (`nmcli`)

---

## Fundamento Teórico: Modos de Generación de IID en Linux
El kernel de Linux controla la generación automática de direcciones *link-local* mediante el parámetro `addr_gen_mode`:

| Valor (`sysctl` / `/proc`) | Modo (`ip link`) | Estándar / Comportamiento |
| :--- | :--- | :--- |
| **`0`** | `eui64` | **EUI-64 (RFC 4291):** Derivado de la dirección MAC física (inserta `ff:fe` en el centro e invierte el 7.º bit). |
| **`1`** | `none` | **Deshabilitado en Kernel:** El kernel delega la generación de direcciones a un demonio en espacio de usuario (`NetworkManager` o `systemd-networkd`). |
| **`2`** | `stable-privacy` | **Privacidad Estable (RFC 7217):** Genera un hash criptográfico constante por red usando `stable_secret`, sin exponer la MAC. |
| **`3`** | `random` | **Aleatorio (RFC 7217):** Genera una semilla aleatoria nueva en cada reinicio del sistema. |

---

## Procedimiento Paso a Paso

### Paso 1: Consultar el modo de generación del IID en el Kernel
Ejecuta el siguiente comando para leer directamente el parámetro de configuración IPv6 de la interfaz `wlp2s0` en el sistema de archivos virtual `/proc`:

```bash
cat /proc/sys/net/ipv6/conf/wlp2s0/addr_gen_mode
```

**Salida obtenida:**
```text
1
```

**Interpretación:**
Un resultado de **`1`** (`none`) indica que el kernel **no** está generando direcciones *link-local* por sí mismo, sino que ha cedido el control total a un gestor de red en espacio de usuario (en Ubuntu Desktop, **NetworkManager**). Por lo tanto, es obligatorio auditar la configuración de `NetworkManager` para conocer el método real aplicado.

---

### Paso 2: Identificar el perfil de conexión activo en NetworkManager
Como `NetworkManager` administra la red mediante perfiles (que pueden tener configuraciones distintas según cada punto de acceso Wi-Fi), primero debes identificar qué perfil está activo sobre la interfaz física `wlp2s0`:

```bash
nmcli -t -f NAME,DEVICE connection show --active | grep wlp2s0
```

**Salida obtenida:**
```text
POCO X6 Pro 5G:wlp2s0
```

**Interpretación:**
* La opción `-t` (*terse*) formatea la salida en columnas separadas por dos puntos (`:`), facilitando el filtrado con `grep`.
* El resultado confirma que la tarjeta inalámbrica `wlp2s0` opera bajo el perfil llamado **`"POCO X6 Pro 5G"`**. Todas las consultas posteriores deben apuntar exactamente a ese nombre de perfil.

---

### Paso 3: Verificar el método de generación del IID en el perfil activo
Consulta específicamente cómo está configurado `NetworkManager` para construir los últimos 64 bits (IID) de las direcciones IPv6 en este perfil:

```bash
nmcli -f ipv6.addr-gen-mode connection show "POCO X6 Pro 5G"
```

**Salida obtenida:**
```text
ipv6.addr-gen-mode:                     stable-privacy
```

**Interpretación:**
El perfil utiliza el estándar **RFC 7217 (*Stable Privacy*)**. Esto significa que `NetworkManager` calcula el IID mediante un algoritmo de *hash* criptográfico que combina el prefijo de red, el nombre de la interfaz y una clave secreta local.
* **Efecto práctico:** La dirección IPv6 no revela la dirección MAC física del equipo (a diferencia de EUI-64), pero se mantiene **constante** cada vez que el sistema se reconecta a `"POCO X6 Pro 5G"`.

---

### Paso 4: Auditar el comportamiento general IPv6 y las extensiones de privacidad
Inspecciona el bloque completo de propiedades IPv6 del perfil para verificar el método de obtención de prefijos y el manejo de direcciones temporales:

```bash
nmcli -f ipv6 connection show "POCO X6 Pro 5G"
```

**Salida completa obtenida:**
```text
ipv6.method:                            auto
ipv6.dns:                               --
ipv6.dns-search:                        --
ipv6.dns-options:                       --
ipv6.dns-priority:                      0
ipv6.addresses:                         --
ipv6.gateway:                           --
ipv6.routes:                            --
ipv6.route-metric:                      -1
ipv6.route-table:                       0 (unspec)
ipv6.routing-rules:                     --
ipv6.ignore-auto-routes:                no
ipv6.ignore-auto-dns:                   no
ipv6.never-default:                     no
ipv6.may-fail:                          sí
ipv6.required-timeout:                  -1 (default)
ipv6.ip6-privacy:                       -1 (unknown)
ipv6.addr-gen-mode:                     stable-privacy
ipv6.ra-timeout:                        0 (default)
ipv6.dhcp-duid:                         --
ipv6.dhcp-iaid:                         --
ipv6.dhcp-timeout:                      0 (default)
ipv6.dhcp-send-hostname:                sí
ipv6.dhcp-hostname:                     --
ipv6.dhcp-hostname-flags:               0x0 (none)
ipv6.token:                             --
```

**Interpretación de las líneas clave:**
1. **`ipv6.method: auto`:** Habilita **SLAAC (RFC 4862)** y DHCPv6 sin estado. La interfaz escucha los mensajes *Router Advertisement* (RA) enviados por el punto de acceso para autoconfigurar sus direcciones globales.
2. **`ipv6.ip6-privacy: -1 (unknown)`:** El valor `-1` indica que el perfil no impone una política propia de direcciones temporales (**RFC 4941 / RFC 8981**), delegando la decisión al parámetro global del kernel (`net.ipv6.conf.all.use_tempaddr`), que en Ubuntu viene configurado por defecto en `2` (habilitar direcciones temporales y priorizarlas para el tráfico saliente).
3. **`ipv6.addr-gen-mode: stable-privacy`:** Confirma que tanto la dirección *link-local* como la dirección global base emplean **RFC 7217**.

---

### Paso 5: Validación cruzada con el estado real de la interfaz
Finalmente, contrasta la configuración auditada con las direcciones IPv6 activas en la tarjeta de red mediante `iproute2`:

```bash
ip -6 addr show dev wlp2s0
```

**Salida obtenida:**
```text
3: wlp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    inet6 2800:2508:11d:ba33:ac73:fc31:646c:d446/64 scope global temporary dynamic 
       valid_lft 6457sec preferred_lft 6457sec
    inet6 2800:2508:11d:ba33:f433:64bf:2cc7:b2a4/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 6457sec preferred_lft 6457sec
    inet6 fe80::25dc:7a7b:9cd5:a458/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

**Interpretación y validación cruzada:**
La interfaz presenta exactamente tres direcciones IPv6 que validan cada parámetro inspeccionado:

1. **Dirección *Link-Local* (`fe80::25dc:7a7b:9cd5:a458/64`):**
   * **Valida Paso 1 y Paso 3:** Su IID (`25dc:7a7b:9cd5:a458`) carece del identificador `ff:fe` propio de EUI-64, demostrando que `NetworkManager` la generó mediante **RFC 7217 (`stable-privacy`)**. La bandera `noprefixroute` confirma que `NetworkManager` gestiona el enrutamiento desde espacio de usuario.
2. **Dirección Global Estable (`2800:2508:11d:ba33:f433:64bf:2cc7:b2a4/64`):**
   * **Valida Paso 3 y Paso 4 (`ipv6.method: auto`):** Combina el prefijo recibido por SLAAC (`2800:2508:11d:ba33::/64`) con un IID opaco estable (`f433:64bf:2cc7:b2a4`) calculado bajo **RFC 7217**.
   * La bandera **`mngtmpaddr`** (*Manage Temporary Addresses*) indica que el kernel utiliza esta dirección como base para crear y renovar direcciones efímeras.
3. **Dirección Global Temporal (`2800:2508:11d:ba33:ac73:fc31:646c:d446/64`):**
   * **Valida Paso 4 (`ipv6.ip6-privacy: -1`):** La etiqueta **`temporary dynamic`** demuestra que el kernel aplicó su política por defecto (**RFC 4941 / RFC 8981**), generando una segunda IP global con un IID aleatorio (`ac73:fc31:646c:d446`) y tiempo de vida limitado (`valid_lft 6457sec`) que se prioriza para conexiones salientes.

---

## Resumen de Estándares y Comportamiento

| Dirección Asignada | Alcance | Estándares Aplicados | Comportamiento Operativo |
| :--- | :--- | :--- | :--- |
| `fe80::25dc:7a7b:9cd5:a458/64` | Enlace local (`scope link`) | **RFC 4291 + RFC 7217** | Fija en esta red; oculta la dirección MAC. |
| `2800:2508:11d:ba33:f433:64bf:2cc7:b2a4/64` | Global (`scope global`) | **RFC 4862 + RFC 7217** | Fija en esta red mientras dure el prefijo; sirve de base (`mngtmpaddr`) para temporales. |
| `2800:2508:11d:ba33:ac73:fc31:646c:d446/64` | Global (`scope global`) | **RFC 4862 + RFC 4941 / 8981** | Efímera (`temporary`); rota periódicamente y se usa por defecto para tráfico saliente. |
