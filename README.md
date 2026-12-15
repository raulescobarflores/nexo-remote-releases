# Nexo Remote — Gestor RDP Local-First y Seguro

[![Sitio Web Oficial](https://img.shields.io/badge/Sitio_Web-nexoremote.netlify.app-00ad9f.svg?style=for-the-badge&logo=netlify)](https://nexoremote.netlify.app/)
[![Plataforma](https://img.shields.io/badge/Plataforma-Windows_10_%7C_11-0078D4.svg?style=for-the-badge&logo=windows)](https://www.microsoft.com/windows)
[![Versión](https://img.shields.io/badge/Versión-v2.2.0-blueviolet.svg?style=for-the-badge)](https://github.com/raulescobarflores/nexo-remote-releases/releases/tag/v2.2.0)
[![Arquitectura](https://img.shields.io/badge/Arquitectura-Local--First_%7C_Zero--Telemetry-10b981.svg?style=for-the-badge)](#)
[![Criptografía](https://img.shields.io/badge/Seguridad-DPAPI_%2B_AES--256--GCM-indigo.svg?style=for-the-badge)](#)
[![Licencia](https://img.shields.io/badge/Licencia-Propiedad_Registrada-242424.svg?style=for-the-badge)](#-términos-de-licencia-y-propiedad-intelectual)

🌐 **Sitio Web Oficial:** [https://nexoremote.netlify.app/](https://nexoremote.netlify.app/)

**Nexo Remote** es una aplicación de escritorio profesional desarrollada por **CordilleraCode** para administradores de sistemas, ingenieros DevOps y equipos de soporte que gestionan múltiples conexiones de Escritorio Remoto (RDP). 

A diferencia de otras soluciones basadas en la nube, Nexo Remote opera bajo una **estricta arquitectura Local-First**: no requiere registro de cuenta, no envía telemetría y almacena todo el inventario de servidores de forma cifrada en tu propio equipo.

---

<p align="center">
  <img src="./public/1.png" alt="Interfaz de Nexo Remote" width="480" style="border-radius: 16px; box-shadow: 0 20px 40px rgba(0,0,0,0.18);" />
</p>

---

## ⚡ Características Principales

### 1. 🛡️ Lanzamiento de VPN por Conexión
Permite asociar programas ejecutables, accesos directos o scripts de red (`.exe`, `.lnk`, `.bat`) de forma individual a cada servidor.
* **Pre-conexión automática:** Levanta el túnel VPN requerido (WireGuard, FortiClient, OpenVPN, Cisco AnyConnect, etc.) antes de iniciar la sesión RDP.
* **Botón de prueba:** Permite verificar la conectividad del túnel directamente desde la ventana de configuración.

### 2. 📝 Bloc de Notas Técnico Integrado
Cada servidor cuenta con un espacio dedicado para documentar notas operativas, credenciales de prueba secundarias, comandos SSH o puertos alternos.
* **Copiado en 1 clic:** Acceso rápido al portapapeles sin necesidad de seleccionar texto manualmente.
* **Indicador visual:** La lista de conexiones resalta con un icono de documento azul las máquinas que poseen notas guardadas.

### 3. ⏱️ Conexión Nativa Efímera (mstsc.exe + cmdkey)
Nexo Remote actúa exclusivamente como gestor y coordinador de credenciales:
* **Aceleración nativa:** Delega la sesión al cliente oficial de Windows (`mstsc.exe`), garantizando el máximo rendimiento sin latencia adicional.
* **Auto-destrucción tras 20 segundos:** Las credenciales inyectadas en memoria se purgan del Administrador de Windows (`cmdkey.exe`) y el archivo temporal `.rdp` se elimina físicamente del disco.

### 4. 🗂️ Historial Limpio en Windows (Jump List)
Al hacer clic derecho en el icono de Nexo Remote en la barra de tareas de Windows, la sección **Recientes** refleja el nombre real configurado del servidor en lugar de identificadores temporales o rutas crudas.

### 5. 🔒 Copias de Seguridad Cifradas (.nexo)
* Exporta e importa tu catálogo completo en formato `.nexo`.
* Cifrado autenticado mediante derivación criptográfica de claves **PBKDF2** y algoritmo **AES-256-GCM** protegido por contraseña maestra.

### 6. 🛡️ Persistencia Total ante Actualizaciones
El instalador conserva íntegramente tu base de datos SQLite en `%APPDATA%\rdp-manager.db`. Si reinstalas, desinstalas o actualizas de versión, no perderás ninguna conexión ni configuración.

---

## 📥 Enlaces Oficiales de Descarga (v2.2.0)

También puedes descargar la aplicación directamente desde la web oficial en [nexoremote.netlify.app](https://nexoremote.netlify.app/) o a través de los enlaces directos de GitHub:

| Formato | Tipo de Paquete | Enlace de Descarga Directa | Suma de Verificación (SHA-256) | Caso de Uso |
| :--- | :--- | :--- | :--- | :--- |
| **`.exe`** | Instalador NSIS Estándar | [**Descargar Nexo Remote Setup 2.2.0.exe**](https://github.com/raulescobarflores/nexo-remote-releases/releases/download/v2.2.0/Nexo.Remote.Setup.2.2.0.exe) | `341f9ca24e990a18530db8dd6189b7add90e5d92711380c43f29385abe748a9a` | Recomendado para usuarios individuales (asistente guiado). |
| **`.msi`** | Windows Installer Package | [**Descargar Nexo Remote 2.2.0.msi**](https://github.com/raulescobarflores/nexo-remote-releases/releases/download/v2.2.0/Nexo.Remote.2.2.0.msi) | `979b8d1bbb6f084e0a44d3f4b3db42e18f2b31e9b7c10b906b490beb2ca1d7cf` | Despliegue corporativo automatizado o políticas GPO. |

---

## 💻 Instalación y Parámetros

### Instalación Estándar (`.exe`)
1. Descarga [Nexo.Remote.Setup.2.2.0.exe](https://github.com/raulescobarflores/nexo-remote-releases/releases/download/v2.2.0/Nexo.Remote.Setup.2.2.0.exe).
2. Ejecuta el instalador y sigue las instrucciones del asistente en pantalla.

### Instalación Silenciosa Corporativa (`.msi`)
Para administradores de red que requieren despliegue desatendido en Active Directory, SCCM o Microsoft Intune:
```cmd
msiexec /i "Nexo.Remote.2.2.0.msi" /qn /norestart
```

### Verificación de Integridad (PowerShell)
Puedes verificar la integridad criptográfica de los instaladores descargados ejecutando:
```powershell
# Para el instalador .exe
Get-FileHash -Algorithm SHA256 "Nexo.Remote.Setup.2.2.0.exe"

# Para el instalador .msi
Get-FileHash -Algorithm SHA256 "Nexo.Remote.2.2.0.msi"
```

---

## 🔐 Especificaciones Técnicas y de Seguridad

| Parámetro | Detalle Técnico |
| :--- | :--- |
| **Sitio Web Oficial** | [https://nexoremote.netlify.app/](https://nexoremote.netlify.app/) |
| **Desarrollador / Organización** | CordilleraCode |
| **Cifrado de Credenciales** | Windows SafeStorage (DPAPI — *Data Protection API*) |
| **Cifrado de Copias de Seguridad** | AES-256-GCM con derivación de clave PBKDF2 (100.000 iteraciones) |
| **Base de Datos Local** | SQLite 3 (`%APPDATA%\rdp-manager.db`) |
| **Privilegios de Ejecución** | Usuario estándar (`asInvoker`) — sin elevación forzada UAC |
| **Sistemas Operativos** | Windows 10 (64-bit) y Windows 11 |
| **Telemetría / Rastreo** | 0% (Totalmente ausente) |

---

## 📜 Términos de Licencia y Propiedad Intelectual

**Copyright © 2026 CordilleraCode. Todos los derechos reservados.**

### 1. Concesión de Uso
Se autoriza a los usuarios individuales y organizaciones la descarga, instalación y ejecución de los binarios oficiales de **Nexo Remote** para la administración legítima de sus conexiones remotas, tanto en entornos personales como corporativos.

### 2. Restricciones de Software Propietario
El software, su código fuente, arquitectura interna, diseño de interfaz y recursos gráficos son propiedad exclusiva de CordilleraCode. Queda expresamente prohibido:
* Descompilar, desensamblar o realizar ingeniería inversa sobre los binarios de la aplicación.
* Modificar, adaptar, traducir o crear obras derivadas basadas en el software.
* Redistribuir, sublicenciar, revender o arrendar el software bajo otra denominación o marca comercial sin autorización previa por escrito.

### 3. Garantía y Exención de Responsabilidad
El software se suministra *"tal cual"* (*as-is*), sin garantías explícitas o implícitas de ningún tipo respecto a su idoneidad para un propósito particular. En ningún caso los desarrolladores serán responsables por interrupciones de red, pérdida de datos o contingencias derivadas del uso indebido de credenciales o configuración incorrecta de endpoints remotos.

---

Para consultas técnicas, soporte o acuerdos corporativos, visita el centro de ayuda en [nexoremote.netlify.app/support](https://nexoremote.netlify.app/support).
