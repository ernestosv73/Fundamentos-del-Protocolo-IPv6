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
