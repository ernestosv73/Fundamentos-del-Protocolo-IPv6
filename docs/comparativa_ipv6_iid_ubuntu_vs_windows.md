# Estudio Comparativo de Laboratorio: Autogeneración de Direcciones IPv6 (Ubuntu Linux vs. Windows)

## Objetivo
Comparar de forma unificada cómo dos sistemas operativos modernos —**Ubuntu 22.04.5 LTS** y **Windows**— implementan los estándares IETF para la autoconfiguración de direcciones IPv6 (**SLAAC**, **RFC 7217** y **RFC 4941 / 8981**) al conectarse a una misma red inalámbrica (`2800:2508:11d:ba33::/64`), contrastando su arquitectura interna, herramientas de auditoría y resultados operativos.

---

## 1. Arquitectura y Control de Generación de IID

Aunque ambos sistemas operan bajo los mismos estándares abiertos del IETF, difieren en dónde reside el control de la pila IPv6 y en la granularidad con la que aplican sus políticas:

| Dimensión | Ubuntu 22.04.5 LTS | Windows (10 / 11) |
| :--- | :--- | :--- |
| **Gestor principal del IID** | Híbrido: el kernel cede el control (`addr_gen_mode = 1`) al demonio en espacio de usuario **NetworkManager**. | Centralizado en la pila nativa **TCP/IP del kernel** (`tcpip.sys`). |
| **Granularidad de configuración** | **Por perfil de conexión** (`nmcli connection`) y por interfaz (`/proc/sys/net/ipv6/conf/<iface>/`). | **Global para todo el sistema** (`Set-NetIPv6Protocol`), afectando a todos los adaptadores por igual. |
| **Política de privacidad por defecto** | `stable-privacy` (RFC 7217) + direcciones temporales activadas (`use_tempaddr = 2`). | `RandomizeIdentifiers = Enabled` (RFC 7217) + `UseTemporaryAddresses = Enabled` (RFC 4941/8981). |
| **Exposición de MAC (EUI-64)** | Deshabilitado por defecto (ningún IID contiene `ff:fe`). | Deshabilitado por defecto (ningún IID contiene `ff:fe`). |

---

## 2. Equivalencia de Comandos de Auditoría

Para auditar el comportamiento de IPv6 en ambos entornos, cada herramienta cumple un rol equivalente dentro de la metodología de diagnóstico:

| Fase de Auditoría | Ubuntu Linux (`bash`) | Windows (`PowerShell` / `CMD`) |
| :--- | :--- | :--- |
| **1. Verificar política de generación IID** | `cat /proc/sys/net/ipv6/conf/wlp2s0/addr_gen_mode`<br>`nmcli -f ipv6.addr-gen-mode connection show "<PERFIL>"` | `Get-NetIPv6Protocol \| Select-Object RandomizeIdentifiers, UseTemporaryAddresses` |
| **2. Auditar SLAAC y privacidad temporal** | `nmcli -f ipv6 connection show "<PERFIL>"` | `Get-NetIPv6Protocol` (propiedades `UseTemporaryAddresses` y `MaxTemporaryAddresses`) |
| **3. Inspeccionar direcciones y origen** | `ip -6 addr show dev wlp2s0` | `Get-NetIPAddress -AddressFamily IPv6 \| Select-Object InterfaceAlias, IPAddress, SuffixOrigin`<br>`ipconfig /all` |

---

## 3. Comparación de Resultados Experimentales (Misma Red)

Ambos equipos fueron auditados bajo el mismo prefijo global asignado por el punto de acceso móvil (`2800:2508:11d:ba33::/64`), generando exactamente **tres direcciones IPv6 activas** en su interfaz inalámbrica:

### A. Dirección *Link-Local* (`fe80::/64`)
Utilizada para el descubrimiento de vecinos (NDP), enrutamiento local y comunicación directa con la puerta de enlace.

| Atributo | Ubuntu 22.04.5 (`wlp2s0`) | Windows (`Wi-Fi`) |
| :--- | :--- | :--- |
| **Dirección asignada** | `fe80::25dc:7a7b:9cd5:a458/64` | `fe80::4c75:ff36:5044:23c7%11` |
| **Indicador de origen** | `scope link noprefixroute` (`stable-privacy`) | `SuffixOrigin: Link` (`RandomizeIdentifiers: Enabled`) |
| **Estándares aplicados** | **RFC 4291 + RFC 7217** | **RFC 4291 + RFC 7217** |
| **Interpretación** | IID opaco generado por NetworkManager sin exponer la MAC; constante en esta red. | IID opaco generado por Windows sin exponer la MAC; el sufijo `%11` indica el *Zone ID* de la interfaz. |

### B. Dirección Global Estable (`2000::/3`)
Dirección enrutable en Internet construida combinando el prefijo anunciado por el router mediante SLAAC con un IID estable.

| Atributo | Ubuntu 22.04.5 (`wlp2s0`) | Windows (`Wi-Fi`) |
| :--- | :--- | :--- |
| **Dirección asignada** | `2800:2508:11d:ba33:f433:64bf:2cc7:b2a4/64` | `2800:2508:11d:ba33:3f65:df1:5dc5:ddde` |
| **Indicador de origen** | `scope global dynamic mngtmpaddr noprefixroute` | `SuffixOrigin: Link` / `Dirección IPv6 (Preferido)` |
| **Estándares aplicados** | **RFC 4862 (SLAAC) + RFC 7217** | **RFC 4862 (SLAAC) + RFC 7217** |
| **Interpretación** | La bandera `mngtmpaddr` indica que el kernel usa esta dirección como base para crear direcciones temporales. | Windows mantiene esta dirección fija mientras dure el prefijo; útil para servicios entrantes o reglas de firewall. |

### C. Dirección Global Temporal (`2000::/3`)
Dirección efímera diseñada para evitar el rastreo de actividad entre sesiones o sitios web dentro de la misma red.

| Atributo | Ubuntu 22.04.5 (`wlp2s0`) | Windows (`Wi-Fi`) |
| :--- | :--- | :--- |
| **Dirección asignada** | `2800:2508:11d:ba33:ac73:fc31:646c:d446/64` | `2800:2508:11d:ba33:4ca5:33c9:7e65:b85f` |
| **Indicador de origen** | `scope global temporary dynamic` | `SuffixOrigin: Random` / `Dirección IPv6 temporal (Preferido)` |
| **Estándares aplicados** | **RFC 4862 + RFC 4941 / RFC 8981** | **RFC 4862 + RFC 4941 / RFC 8981** |
| **Interpretación** | Generada automáticamente por el kernel (`use_tempaddr = 2`) y priorizada para conexiones salientes. | Generada con un sufijo aleatorio (`Random`) y marcada como `(Preferido)` para navegación y tráfico saliente. |

---

## 4. Conclusiones Clave del Análisis Comparativo

1. **Convergencia en privacidad por defecto:** Tanto Ubuntu 22.04.5 LTS como Windows han abandonado por completo el esquema heredado **EUI-64** (basado en la dirección MAC) en favor de **RFC 7217** (*Stable Privacy*), garantizando que el identificador físico de la tarjeta de red nunca quede expuesto en los paquetes IPv6.
2. **Doble capa de identidad global:** Ambos sistemas implementan simultáneamente una dirección global estable (para consistencia dentro de la subred) y una dirección global temporal (**RFC 4941 / RFC 8981**) que asume el rol principal en conexiones salientes.
3. **Diferencia en administración:** Mientras que **Ubuntu** ofrece flexibilidad granular permitiendo asignar modos distintos por cada red Wi-Fi mediante perfiles de `NetworkManager` (`nmcli`), **Windows** aplica una política uniforme a toda la pila de red mediante PowerShell (`Get-NetIPv6Protocol`), identificando de forma explícita el método de creación mediante la propiedad `SuffixOrigin` (`Link` frente a `Random`).
