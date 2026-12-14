# Práctica de laboratorio: Comprobación de configuraciones IPv6

## Comprobación en SO Windows

**Objetivo:** Verificar empíricamente los mecanismos de autoconfiguración de direcciones IPv6, la generación de Identificadores de Interfaz (IID) y el comportamiento de las Extensiones de Privacidad en un sistema operativo Windows moderno.

**Requisitos:**
- Equipo con sistema operativo Windows 10 o 11.
- Permisos de administrador (para ejecutar PowerShell).
- Interfaces de red activas (Wi-Fi y/o Ethernet).

---

## Procedimiento

### Paso 1: Verificar el estado de las Extensiones de Privacidad

Abre **PowerShell** como administrador y ejecuta el siguiente comando para comprobar si el sistema está configurado para generar identificadores aleatorios y usar direcciones temporales:

```powershell
Get-NetIPv6Protocol | Select-Object RandomizeIdentifiers, UseTemporaryAddresses
```
**Salida esperada**
```
RandomizeIdentifiers UseTemporaryAddresses
-------------------- ---------------------
             Enabled               Enabled
```
### Paso 2: Inspeccionar las direcciones IPv6 y su origen

En la misma consola de PowerShell, ejecuta el siguiente comando para listar todas las direcciones IPv6 asignadas a las interfaces y el origen de su sufijo (IID):

```powershell
Get-NetIPAddress -AddressFamily IPv6 | Select-Object InterfaceAlias, IPAddress, SuffixOrigin
```
**Salida esperada**
```
InterfaceAlias                IPAddress                              SuffixOrigin
--------------                ---------                              ------------
Ethernet                      fe80::19b3:c77e:15f2:4aae%14                   Link
Wi-Fi                         fe80::4c75:ff36:5044:23c7%11                   Link
Wi-Fi                         2800:2508:11d:ba33:4ca5:33c9:7e65:b85f       Random
Wi-Fi                         2800:2508:11d:ba33:3f65:df1:5dc5:ddde          Link
```
### Paso 3: Validación cruzada con ipconfig

Abre el Símbolo del sistema (CMD) y ejecuta el comando clásico de comprobación de configuración de red para observar cómo el sistema operativo etiqueta estas direcciones para el usuario:
```
ipconfig /all
```
**Resumen de salida esperada**
```
Adaptador de LAN inalámbrica Wi-Fi:

   Dirección IPv6 . . . . . . . . . . : 2800:2508:11d:ba33:3f65:df1:5dc5:ddde(Preferido)
   Dirección IPv6 temporal. . . . . . : 2800:2508:11d:ba33:4ca5:33c9:7e65:b85f(Preferido)
   Vínculo: dirección IPv6 local. . . : fe80::4c75:ff36:5044:23c7%11(Preferido)
```
## Preguntas de revisión
Analiza las salidas de los comandos anteriores y responde las siguientes preguntas:

1. ¿Qué mecanismos utilizó el sistema operativo para la generación de los IID observados en las direcciones?
2. ¿Cuántas direcciones IPv6 de tipo link-local visualiza en el equipo y por qué?
3. Para las direcciones IPv6 Global Unicast (`2800:...`), ¿cuál es la dirección que utiliza el sistema para conexiones salientes hacia Internet? ¿Cuál es la dirección utilizada para conexiones entrantes?
