# 02 - Sincronización Horaria Corporativa (NTP / Chrony)

## 01 Arquitectura y Requisitos

El servicio **Chrony (`chronyd`)** actúa como servidor horario local (NTP) en CentOS Stream para sincronizar el reloj del equipo anfitrión Windows. Mantener la precisión temporal es crítico para la correlación de registros de auditoría (*logs*) y la validez de certificados criptográficos.

* **Protocolo y Puerto:** UDP / Puerto `123`
* **Demonio en CentOS:** `chronyd`
* **Cliente:** Servicio de Hora de Windows (`w32time`)
* **Topología:** Host Windows (desconfigurado intencionalmente) consultando por red Bridge a la IP del servidor CentOS Stream.

---

## 02 Despliegue y Configuración

### 1. Instalación y habilitación de Chrony en CentOS
```bash
sudo dnf install -y chrony
sudo systemctl enable --now chronyd
```

### 2. Configuración como servidor NTP local
Se edita el archivo `/etc/chrony.conf` para permitir que los equipos de la subred local (modo Bridge) consulten la hora al servidor CentOS:

```bash
sudo nano /etc/chrony.conf
```

Se descomenta y ajusta la directiva `allow` con el segmento de red local (ajustar según la subred del laboratorio, por ejemplo `192.168.1.0/24` o `10.0.0.0/8`), y se habilita `local stratum 10` como respaldo:

```text
# Permitir consultas de clientes NTP en la red local
allow 192.168.0.0/16

# Servir la hora local incluso si no hay conexión a Internet
local stratum 10
```

Se reinicia el servicio y se verifica la sincronización de fuentes en CentOS:
```bash
sudo systemctl restart chronyd
chronyc tracking
chronyc sources -v
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### 1. Apertura del puerto 123/UDP en Firewalld
El protocolo NTP utiliza exclusivamente el puerto **123 UDP**. Se habilita el servicio en el cortafuegos:

```bash
sudo firewall-cmd --permanent --add-service=ntp
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

### 2. Contextos y Seguridad en SELinux
Se comprueba que `chronyd` se ejecuta bajo su dominio confinado (`chronyd_t`) y que el puerto `123/udp` está etiquetado como `ntp_port_t`:

```bash
ps -eZ | grep chronyd
sudo semanage port -l | grep 123
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### 1. Prueba de sincronización desde Windows (Cliente)
1. **Desconfiguración intencional:** En Windows, cambiar manualmente la hora (adelantar/atrasar minutos) o modificar la zona horaria desde *Configuración > Hora e idioma*.
2. **Sincronización con CentOS:** Abrir **CMD como Administrador** en Windows y ejecutar los siguientes comandos apuntando a la IP de la máquina virtual CentOS:

```cmd
net start w32time
w32tm /config /manualpeerlist:"<IP_DE_CENTOS>" /syncfromflags:manual /reliable:YES /update
w32tm /resync /force
w32tm /query /status
```

3. Comprobar en CentOS los clientes conectados mediante `sudo chronyc clients` y verificar en Windows que el reloj recuperó la hora exacta.

> **[INSERTAR AQUÍ CAPTURAS DE PANTALLA: 1) Reloj de Windows desconfigurado, 2) Ejecución de `w32tm /resync` en CMD y `chronyc clients` en CentOS, 3) Reloj de Windows sincronizado]**

### 2. Plan de Contingencia y Troubleshooting

| Incidente en Producción | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| **1. Error `El equipo no se sincronizó porque no había datos de tiempo disponibles` en Windows** | El puerto `123/UDP` está bloqueado en `firewalld` o la directiva `allow` en `/etc/chrony.conf` no incluye la IP de Windows. | Verificar `firewall-cmd --list-all` (debe aparecer `ntp`) y confirmar que el rango de red en `allow` coincida con la IP del host Windows. |
| **2. Desfase horario rompe certificados SSL/TLS o sesiones Kerberos** | El servicio `chronyd` está detenido o el servidor virtualizado sufrió deriva de reloj (*clock drift*) tras suspender la VM. | Ejecutar `sudo chronyc makestep` para forzar el ajuste inmediato del reloj del sistema sin esperar correcciones graduales. |
| **3. El servicio `w32time` en Windows no responde** | El servicio de hora de Windows está detenido o deshabilitado por defecto en entornos de grupo de trabajo. | Ejecutar `sc config w32time start= auto` y `net start w32time` desde una consola CMD con privilegios de administrador. |
