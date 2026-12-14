# Práctica de Laboratorio: Auditoría de Métodos de Autogeneración de Direcciones IPv6 en Windows

## Objetivo
Determinar qué estándares IETF (SLAAC, EUI-64, RFC 7217, RFC 4941/8981) utiliza la pila TCP/IP de Windows para generar sus Identificadores de Interfaz (IID) y direcciones IPv6, correlacionando la configuración global del protocolo IPv6 en PowerShell con el estado operativo reportado por el sistema.

## Entorno de Referencia
* **Sistema Operativo:** Windows (Windows 10 / Windows 11)
* **Interfaz de red principal:** `Wi-Fi` (Índice de interfaz `%11`) e interfaz secundaria `Ethernet` (`%14`)
* **Herramientas de auditoría:** PowerShell (módulo `NetTCPIP`) y Símbolo del sistema (`ipconfig`)

---

## Fundamento Teórico: Modos de Generación de IID en Windows
A diferencia de Linux (que permite elegir el modo por interfaz desde `/proc` o `NetworkManager`), Windows gestiona la generación de identificadores IPv6 a nivel global en su pila TCP/IP mediante dos parámetros principales de `Get-NetIPv6Protocol`:

| Parámetro PowerShell | Valores Posibles | Estándar / Comportamiento |
| :--- | :--- | :--- |
| **`RandomizeIdentifiers`** | `Enabled` / `Disabled` | **`Enabled`:** Genera IID opacos y estables por red sin usar la dirección MAC (**RFC 7217** / comportamiento propietario equivalente).<br>**`Disabled`:** Utiliza el formato **EUI-64 (RFC 4291)** derivado de la dirección MAC física (inserta `ff:fe` en el centro). |
| **`UseTemporaryAddresses`** | `Enabled` / `Disabled` / `Always` | **`Enabled`:** Genera direcciones globales temporales (**RFC 4941 / RFC 8981**) que rotan periódicamente y se priorizan para conexiones salientes.<br>**`Disabled`:** Solo mantiene la dirección global base sin direcciones efímeras. |

---

## Procedimiento Paso a Paso

### Paso 1: Consultar la política global del protocolo IPv6 en PowerShell
Ejecuta el siguiente *cmdlet* en PowerShell para verificar si Windows tiene activada la aleatorización de identificadores de interfaz (IID) y el uso de direcciones temporales:

```powershell
Get-NetIPv6Protocol | Select-Object RandomizeIdentifiers, UseTemporaryAddresses
```

**Salida obtenida:**
```text
RandomizeIdentifiers UseTemporaryAddresses
-------------------- ---------------------
             Enabled               Enabled
```

**Interpretación:**
1. **`RandomizeIdentifiers: Enabled`:** Windows tiene deshabilitado el antiguo método EUI-64 basado en la dirección MAC. En su lugar, genera Identificadores de Interfaz (IID) opacos y persistentes por cada red a la que se conecta (**RFC 7217**), protegiendo la identidad física del hardware.
2. **`UseTemporaryAddresses: Enabled`:** El sistema operativo aplica las extensiones de privacidad (**RFC 4941 / RFC 8981**), creando direcciones globales temporales adicionales que caducan y se renuevan periódicamente para ocultar el rastro del equipo en el tráfico saliente hacia Internet.

---

### Paso 2: Inspeccionar las direcciones IPv6 activas y el origen de su sufijo (`SuffixOrigin`)
Para comprobar cómo se materializa la política anterior en cada adaptador de red y qué mecanismo originó los últimos 64 bits (sufijo o IID) de cada dirección, ejecuta:

```powershell
Get-NetIPAddress -AddressFamily IPv6 | Select-Object InterfaceAlias, IPAddress, SuffixOrigin
```

**Salida obtenida:**
```text
InterfaceAlias                IPAddress                              SuffixOrigin
--------------                ---------                              ------------
Ethernet                      fe80::19b3:c77e:15f2:4aae%14                   Link
Wi-Fi                         fe80::4c75:ff36:5044:23c7%11                   Link
Wi-Fi                         2800:2508:11d:ba33:4ca5:33c9:7e65:b85f       Random
Wi-Fi                         2800:2508:11d:ba33:3f65:df1:5dc5:ddde          Link
```

**Interpretación:**
La propiedad **`SuffixOrigin`** revela el mecanismo exacto utilizado por Windows para construir el IID de cada dirección:
* **`SuffixOrigin = Link`:** Indica que el sufijo (IID) fue generado localmente de forma determinista pero opaca gracias a `RandomizeIdentifiers = Enabled` (**RFC 7217**). Esto aplica tanto a las direcciones *link-local* (`fe80::/64`) de `Ethernet` (`%14`) y `Wi-Fi` (`%11`), como a la dirección global base de `Wi-Fi` (`2800:2508:11d:ba33:3f65:df1:5dc5:ddde`). Ninguna contiene el patrón `ff:fe` de EUI-64.
* **`SuffixOrigin = Random`:** Indica que el sufijo fue generado de forma puramente aleatoria y temporal gracias a `UseTemporaryAddresses = Enabled` (**RFC 4941 / RFC 8981**), correspondiendo a la dirección `2800:2508:11d:ba33:4ca5:33c9:7e65:b85f`.

---

### Paso 3: Validación cruzada con la herramienta clásica de red (`ipconfig /all`)
Finalmente, contrasta los datos estructurados de PowerShell con la salida tradicional de configuración de red en Windows:

```cmd
ipconfig /all
```

**Salida resumida obtenida (adaptador inalámbrico):**
```text
Adaptador de LAN inalámbrica Wi-Fi:

   Dirección IPv6 . . . . . . . . . . : 2800:2508:11d:ba33:3f65:df1:5dc5:ddde(Preferido)
   Dirección IPv6 temporal. . . . . . : 2800:2508:11d:ba33:4ca5:33c9:7e65:b85f(Preferido)
   Vínculo: dirección IPv6 local. . . : fe80::4c75:ff36:5044:23c7%11(Preferido)
```

**Interpretación y validación cruzada:**
La salida de `ipconfig /all` confirma exactamente la correspondencia de las tres direcciones activas en `Wi-Fi`:

1. **`Vínculo: dirección IPv6 local` (`fe80::4c75:ff36:5044:23c7%11`):**
   * **Valida Paso 1 (`RandomizeIdentifiers: Enabled`) y Paso 2 (`SuffixOrigin: Link`):** Su IID (`4c75:ff36:5044:23c7`) es opaco, carece de `ff:fe` y permanece fijo para esta interfaz en esta red (**RFC 4291 + RFC 7217**). El sufijo `%11` identifica el *Zone ID* (índice de interfaz) necesario para enrutar tráfico *link-local*.
2. **`Dirección IPv6` (`2800:2508:11d:ba33:3f65:df1:5dc5:ddde`):**
   * **Valida Paso 1 (`RandomizeIdentifiers: Enabled`) y Paso 2 (`SuffixOrigin: Link`):** Combina el prefijo de red aprendido mediante *Router Advertisements* / **SLAAC (RFC 4862)** (`2800:2508:11d:ba33::/64`) con un IID estable y privado (**RFC 7217**).
3. **`Dirección IPv6 temporal` (`2800:2508:11d:ba33:4ca5:33c9:7e65:b85f`):**
   * **Valida Paso 1 (`UseTemporaryAddresses: Enabled`) y Paso 2 (`SuffixOrigin: Random`):** Confirma explícitamente que se trata de una dirección efímera generada bajo **RFC 4941 / RFC 8981**, marcada como `(Preferido)` para que las aplicaciones salientes (navegadores, clientes) la utilicen por defecto en lugar de la dirección estable.

---

## Resumen de Estándares y Comportamiento

| Dirección Asignada (`Wi-Fi`) | Etiqueta `ipconfig` / `SuffixOrigin` | Estándares Aplicados | Comportamiento Operativo |
| :--- | :--- | :--- | :--- |
| `fe80::4c75:ff36:5044:23c7%11` | `Vínculo: dirección IPv6 local` / `Link` | **RFC 4291 + RFC 7217** | Fija en esta red; oculta la dirección MAC física. |
| `2800:2508:11d:ba33:3f65:df1:5dc5:ddde` | `Dirección IPv6` / `Link` | **RFC 4862 + RFC 7217** | Global estable en esta red mientras dure el prefijo; apta para conexiones entrantes. |
| `2800:2508:11d:ba33:4ca5:33c9:7e65:b85f` | `Dirección IPv6 temporal` / `Random` | **RFC 4862 + RFC 4941 / 8981** | Global efímera; rota periódicamente y se prioriza para tráfico saliente. |
