# 01 - Servicio de Administración Remota Segura (SSH)

## 01 Arquitectura y Requisitos

El servicio **OpenSSH (`sshd`)** permite la administración remota cifrada del servidor CentOS Stream desde el equipo anfitrión Windows mediante el cliente **MobaXterm**, evitando el acceso directo a la consola hipervisora.

* **Protocolo y Puerto:** TCP / Puerto `22`
* **Modo de Red:** Adaptador Puente (Bridge) en VirtualBox con visibilidad directa en la LAN.
* **Paquetes Requeridos:** `openssh-server`, `openssh-clients`
* **Cliente Remoto:** MobaXterm (Windows)

---

## 02 Despliegue y Configuración

### 1. Verificación e inicio del servicio
En CentOS Stream, el demonio `sshd` viene preinstalado. Se verifica su estado y se asegura su arranque automático:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo systemctl status sshd
```

### 2. Endurecimiento básico (Hardening)
Se edita el archivo de configuración principal `/etc/ssh/sshd_config` para reforzar la seguridad del acceso administrativo:

```bash
sudo nano /etc/ssh/sshd_config
```

Parámetros recomendados aplicados:
```text
Port 22
PermitRootLogin no
MaxAuthTries 3
PubkeyAuthentication yes
PasswordAuthentication yes
```

Se valida la sintaxis de la configuración y se reinicia el demonio:
```bash
sudo sshd -t
sudo systemctl restart sshd
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### 1. Configuración de Firewalld
Se garantiza que el servicio SSH esté permitido de forma permanente en la zona activa del cortafuegos:

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 2. Políticas de SELinux
SELinux protege el demonio `sshd` restringiendo el puerto de escucha al contexto `ssh_port_t`. Se verifica que el modo esté activo (`Enforcing`) y el puerto asignado:

```bash
getenforce
sudo semanage port -l | grep ssh
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### 1. Validación de conexión desde MobaXterm
1. Obtener la dirección IP de CentOS Stream ejecutando `ip a`.
2. Abrir **MobaXterm** en Windows, seleccionar **Session > SSH**, ingresar la IP del servidor, el usuario administrativo y el puerto `22`.
3. Verificar el acceso exitoso a la terminal remota.

> **[INSERTAR AQUÍ CAPTURA DE PANTALLA DE LA SESIÓN SSH EN MOBAXTERM Y SALIDA DE `systemctl status sshd`]**

### 2. Plan de Contingencia y Troubleshooting

| Incidente en Producción | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| **1. `Connection timed out` al conectar desde MobaXterm** | La máquina virtual está en modo NAT en lugar de Bridge, o el firewall bloquea el tráfico entrante. | Cambiar el adaptador de VirtualBox a **Modo Puente**, renovar IP (`sudo nmcli connection up enp0s3`) y verificar `--add-service=ssh` en `firewall-cmd`. |
| **2. `Permission denied (publickey,password)`** | Intento de inicio de sesión directo con `root` (bloqueado por política) o contraseña incorrecta repetida. | Iniciar sesión con el usuario estándar del sistema y escalar privilegios internamente mediante `sudo -i` o `su -`. |
| **3. Error `Job for sshd.service failed` tras cambiar de puerto** | SELinux bloquea `sshd` si se configura un puerto distinto al 22 sin registrarlo en la política. | Registrar el nuevo puerto en SELinux con `sudo semanage port -a -t ssh_port_t -p tcp <PUERTO>` y abrirlo en `firewall-cmd`. |
