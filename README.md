# 🛡️ IPsec Site-to-Site VPN en FortiGate (FortiOS)

## 👤 Perfil del Autor
- **Ingeniero/Desarrollador:** Edgardy Olivero Flores
- **Especialidad:** Seguridad Informática y Redes

## 🗺️ Arquitectura de Red
![Diagrama de Topología](Topologia%20Fortigate%20STS.png)

## ⚙️ Resumen Técnico
Este repositorio documenta el diseño, aprovisionamiento y despliegue de una infraestructura **VPN Site-to-Site** utilizando firewalls de próxima generación (NGFW) **Fortinet FortiGate** (FortiOS 7.0.9). 

La implementación demuestra la interoperabilidad perimetral y el uso de herramientas de orquestación gráfica (IPsec VPN Wizard) para el despliegue estandarizado de túneles seguros. A diferencia de un router tradicional, el despliegue en FortiGate no solo establece la negociación criptográfica de las Fases 1 y 2, sino que automatiza la creación de los objetos de red, las interfaces lógicas de túnel y las políticas de seguridad (Firewall Policies) bidireccionales necesarias para permitir el flujo de datos.

### 🔐 Estructura del Despliegue Perimetral
La solución se construyó integrando configuración por línea de comandos (CLI) para la infraestructura base y la GUI para la capa criptográfica:
* **Capa Base (CLI):** * Mapeo de interfaces físicas (`port1` para WAN, `port2` para LAN).
  * Asignación estática de direccionamiento IP público y privado.
  * Habilitación controlada de protocolos de gestión administrativa (`allowaccess ping https ssh http`).
  * Enrutamiento estático (Ruta 0.0.0.0/0 hacia la pasarela del ISP).
* **Capa Criptográfica (IPsec Wizard):** * *Gateway Remoto:* Vinculación de la IP pública del FortiGate adyacente.
  * *Autenticación:* Uso de Pre-Shared Key (PSK) para el establecimiento inicial.
  * *Control de Subredes:* Definición explícita de las subredes locales y remotas (ej. `10.1.1.0/24` hacia `10.2.2.0/24`) para la auto-generación de selectores (Fase 2) y políticas de enrutamiento estático interno.

## 🛠️ Archivos en este Repositorio
* `Site1_FGT.conf` / `Site2_FGT.conf`: Contienen los scripts de exportación de la configuración base (Interfaces y Ruteo) extraídos directamente de la terminal del equipo. La orquestación IPsec se integró posteriormente vía el portal HTTPS de administración.

## 🔍 Auditoría y Diagnóstico en FortiOS
Para auditar el estado del túnel desde la terminal del firewall, se utilizan los siguientes comandos de diagnóstico avanzados:

```bash
# Validar el resumen y estado del túnel IPsec (UP/DOWN)
get vpn ipsec tunnel summary

# Diagnóstico profundo de los selectores activos y flujo de Fase 2
diagnose vpn tunnel list

# Depuración en tiempo real del proceso de negociación IKE (Troubleshooting)
diagnose debug application ike -1
diagnose debug enable

# Monitorear la tabla de enrutamiento para asegurar la ruta hacia la VPN
get router info routing-table all
