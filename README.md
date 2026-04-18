# 🕵️‍♂️ TryHackMe: Ice CTF

**Autor:** Córdoba

**Fecha:** 19/04/2026

**Categoría:** Windows Exploitation & Post-Exploitation / eJPT

**Objetivo:** 10.129.135.68

## 1. Reconocimiento Inicial y Escaneo de Puertos
El primer paso de la auditoría consistió en verificar la conectividad con la máquina objetivo y realizar un escaneo de puertos para identificar la superficie de ataque.

* **Comprobación de red y Escaneo de Puertos:** Confirmé la conectividad mediante trazas ICMP (ping) y posteriormente utilicé Nmap. El escaneo reveló los puertos estándar de Windows (135, 139, 445 SMB, 3389 RDP) y un servicio crítico ejecutándose en el puerto 8000, identificado como **Icecast streaming media server**.
* *Evidencia:*
   <img width="943" height="704" alt="nmap_inicial_ping" src="https://github.com/user-attachments/assets/010f2595-95bb-4d5e-b41c-6a8164189c99" />

## 2. Explotación Inicial (Initial Access)
Con la confirmación del servicio vulnerable (Icecast), procedí a la fase de explotación utilizando Metasploit Framework.

* **Preparación del entorno y Búsqueda de Exploit:** Creé un espacio de trabajo dedicado (`workspace -a Ice`) para mantener la auditoría organizada. Posteriormente, utilicé el comando `search icecast`, localizando el módulo `exploit/windows/http/icecast_header` que aprovecha un desbordamiento de búfer.
* *Evidencia:*
    <img width="950" height="633" alt="abrimos_msf_search_icecast" src="https://github.com/user-attachments/assets/8145f0d2-b3db-4560-97e8-add9cc1ac216" />

* **Ejecución y Acceso:** Configuré los parámetros del exploit (`RHOSTS` y `LHOST`) y lancé el ataque. La vulnerabilidad fue explotada con éxito, otorgándome la primera sesión de Meterpreter (Session 1).
* *Evidencia:*
    <img width="954" height="935" alt="conseguimos_meterpreter" src="https://github.com/user-attachments/assets/8c5123c8-7f3a-469c-b8b1-7e6ce9354be1" />

* **Enumeración Básica:** Dentro del sistema, ejecuté `sysinfo` para confirmar la arquitectura (Windows 7 OS, x64) y `getuid`, confirmando que tenía acceso como un usuario estándar (`Dark-PC\Dark`).
* *Evidencia:*
    <img width="861" height="224" alt="enum_basico" src="https://github.com/user-attachments/assets/34fdb7e6-ec10-4739-9ef3-4b8e92527ba3" />

## 3. Escalada de Privilegios (Privilege Escalation)
Dado que el acceso inicial era con un usuario sin privilegios máximos, el siguiente objetivo fue elevar nuestros permisos a `NT AUTHORITY\SYSTEM`.

* **Reconocimiento de Vulnerabilidades Locales:** Utilicé el módulo `post/multi/recon/local_exploit_suggester` sobre mi sesión actual. La herramienta identificó múltiples vectores de escalada, destacando una vulnerabilidad en el Control de Cuentas de Usuario (UAC) mediante `eventvwr`.
* *Evidencia:*
    <img width="954" height="875" alt="local_exploit_suggest" src="https://github.com/user-attachments/assets/2e9c226e-351c-438f-ba4d-563bb32f9edd" />

* **Bypass UAC:** Puse mi sesión actual en segundo plano y cargué el módulo `exploit/windows/local/bypassuac_eventvwr`. Tras configurar la sesión original como objetivo, lo ejecuté, obteniendo una nueva sesión de Meterpreter (Session 3) con integridad alta.
* *Evidencia:*
    <img width="952" height="953" alt="cambiamos_herramienta" src="https://github.com/user-attachments/assets/ee8001c0-7849-4433-bc48-a25faf530ae8" />

* **Migración a SYSTEM y Verificación:** Para consolidar el acceso, realicé una migración de procesos (migrate) a un servicio con autoridad del sistema. Al ejecutar `getprivs`, confirmé que ahora disponía de todos los privilegios de administrador habilitados (como `SeDebugPrivilege`).
* *Evidencia:*
    <img width="936" height="948" alt="migrate_autoritive" src="https://github.com/user-attachments/assets/284373c1-4474-43c0-a868-93f4090c58c9" />
    <img width="937" height="972" alt="getprivs_segundaTool" src="https://github.com/user-attachments/assets/b2a629e2-d664-4e89-932a-96c88f4abfa1" />

## 4. Post-Explotación y Saqueo (Looting)
Con control total sobre el sistema Windows, procedí a la fase de recolección de credenciales y establecimiento de persistencia.

* **Extracción de Credenciales en Memoria (Kiwi):** Cargué la extensión Kiwi (versión integrada de Mimikatz en Metasploit) mediante el comando `load kiwi`. Utilizando el comando `creds_all`, logré extraer contraseñas en claro y hashes almacenados en la memoria LSASS.
* *Evidencias:*
    <img width="903" height="640" alt="cargamos_kiwi" src="https://github.com/user-attachments/assets/b16e138f-63e4-4154-bf3f-41068c19d27d" />
    <img width="974" height="786" alt="creds_all" src="https://github.com/user-attachments/assets/fc55b032-37ef-400b-9696-3e3a93070f34" />

* **Volcado SAM y Persistencia RDP:** Para asegurar el acceso y recopilar el resto de credenciales locales, ejecuté el comando clásico `hashdump`, extrayendo los hashes NTLM de los usuarios Administrador, Dark y Guest. Finalmente, para facilitar futuros movimientos laterales, habilité el servicio de Escritorio Remoto (RDP) utilizando el script `post/windows/manage/enable_rdp`.
* *Evidencia:*
    <img width="948" height="291" alt="hashdump_enable_rdp" src="https://github.com/user-attachments/assets/d6bd184d-07a0-4210-80df-98b5edda0720" />

## ✅ Conclusiones
Se han identificado y explotado con éxito varios vectores de vulnerabilidad en este host, demostrando un nivel deficiente de parcheo y fortificación:

1.  **Software Obsoleto y Vulnerable:** Mantener un servicio multimedia anticuado (Icecast) expuesto al exterior sin las actualizaciones pertinentes permitió la ejecución remota de código (RCE) y el acceso inicial al sistema.
2.  **Deficiencias en el Control de Cuentas de Usuario (UAC):** La configuración por defecto del UAC en Windows 7 permitió ser evadida (Bypass UAC) mediante el secuestro de registros del visor de eventos (`eventvwr`), facilitando la escalada de privilegios a Administrador.
3.  **Exposición de Credenciales en Memoria:** La falta de protecciones modernas como LSA Protection y Credential Guard permitió el volcado exitoso de contraseñas y hashes NTLM utilizando herramientas post-explotación (Mimikatz/Kiwi).
