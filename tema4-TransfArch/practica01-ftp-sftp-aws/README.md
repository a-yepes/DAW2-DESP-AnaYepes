# Práctica 01. FTP y SFTP sobre AWS EC2

## 1. Datos del alumno

| Campo | Valor |
|---|---|
| Nombre y apellidos | Ana Yepes Campillo |
| Usuario GitHub | `a-yepes` |
| ID_ALUMNO | `ayepes` |
| IP pública EC2 usada en las pruebas | `100.31.251.198` |
| Región AWS | us-east-1 (AWS Academy Learner Lab) |


### Identificadores utilizados

| Elemento | Valor |
|---|---|
| Nombre instancia EC2 | `tema4-pract01-ec2-ftp-ayepes` |
| Hostname | `ftp-ayepes` |
| Grupo | `grupo_ayepes` |
| Usuario FTP/SFTP | `ftp_ayepes` |
| Banner VSFTPD | `Servidor FTP de Ana Yepes Campillo (ayepes)` |
| Fichero de transferencia | `prueba_ayepes.txt` |

## 2. Arquitectura

![Arquitectura de la práctica](docs/arquitectura-practica01.jpg)

```text
Cliente Windows (PowerShell, FileZilla)
│
├── FTP  (control TCP 21, datos activo / pasivo 40000-40100)
├── SFTP (TCP 22, sobre SSH)
      │
      ▼  [Security Group sg-ftp-ayepes: TCP 22, 21, 40000-40100 desde Mi IP]
AWS EC2 Ubuntu 24.04 (hostname: ftp-ayepes)
│
├── VSFTPD  (/etc/vsftpd.conf)
└── OpenSSH (sshd + subsistema sftp)
```

## 3. Infraestructura desplegada en AWS EC2

| Parámetro | Valor |
|---|---|
| Nombre | `tema4-pract01-ec2-ftp-ayepes` |
| AMI | Ubuntu Server 24.04 LTS (x86_64) |
| Tipo | `t3a.medium` (2 vCPU, 4 GiB) |
| Par de claves | `vockey` (fichero guardado fuera del repositorio) |
| Red | VPC por defecto, IP pública asignada automáticamente |

### Security Group `sg-ftp-ayepes` (reglas de entrada)

| Tipo | Protocolo | Puertos | Origen | Propósito |
|---|---|---|---|---|
| SSH | TCP | 22 | Mi IP | Administración remota y SFTP |
| TCP personalizado | TCP | 21 | Mi IP | Canal de control FTP |
| TCP personalizado | TCP | 40000-40100 | Mi IP | Canal de datos FTP en modo pasivo |

He usado "Mi IP" en lugar de `0.0.0.0/0` porque FTP envía la contraseña en claro: así el servidor solo es accesible desde mi conexión. En modo activo no hace falta abrir ningún puerto de entrada extra, porque es el servidor quien inicia la conexión de datos (tráfico saliente, permitido por defecto).

![EC2 y Security Group](capturas/01-ec2-security-group.png)

## 4. Conexión SSH y hostname

```powershell
ssh -i "$env:USERPROFILE\.ssh\vockey.pem" ubuntu@100.31.251.198
```

```bash
sudo hostnamectl set-hostname ftp-ayepes
echo "preserve_hostname: true" | sudo tee /etc/cloud/cloud.cfg.d/99-preserve-hostname.cfg
grep -q "ftp-ayepes" /etc/hosts || echo "127.0.1.1 ftp-ayepes" | sudo tee -a /etc/hosts
exec bash
hostname
uname -a
```

`preserve_hostname: true` evita que cloud-init restaure el nombre `ip-172-31-...` al reiniciar el laboratorio.

![SSH conectado](capturas/02-ssh-conectado.png)

## 5. Instalación de VSFTPD

```bash
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a apt upgrade -y
sudo DEBIAN_FRONTEND=noninteractive apt install -y vsftpd
sudo systemctl status vsftpd --no-pager
```

Las variables `DEBIAN_FRONTEND` y `NEEDRESTART_MODE` evitan el diálogo interactivo de *needrestart* de Ubuntu 24.04.

![VSFTPD instalado](capturas/07-vsftpd-instalado.png)

## 6. Usuarios y grupos

```bash
sudo groupadd grupo_ayepes
sudo adduser ftp_ayepes            # Full Name: Ana Yepes Campillo
sudo usermod -aG grupo_ayepes ftp_ayepes
groups ftp_ayepes
id ftp_ayepes
```

| Elemento | Detalle |
|---|---|
| Grupo `grupo_ayepes` | Grupo secundario para los usuarios de transferencia |
| Usuario `ftp_ayepes` | Usuario local del sistema, con home `/home/ftp_ayepes`, miembro de `ftp_ayepes` y `grupo_ayepes` |

La contraseña del usuario no se incluye en este repositorio.

![Usuarios y grupos](capturas/03-usuarios-grupos.png)

## 7. Configuración de VSFTPD (`config/vsftpd.conf`)

Antes de modificarlo hice una copia de seguridad (`/etc/vsftpd.conf.bak`). El fichero se escribió completo y la IP pública se obtuvo del servicio de metadatos de la instancia (IMDSv2), para no teclearla a mano:

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
IP_PUB=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4)
```

El fichero completo está en [`config/vsftpd.conf`](config/vsftpd.conf), descargado del servidor por SFTP.

| Directiva | Valor | Función |
|---|---|---|
| `anonymous_enable` | `NO` | Desactiva el acceso anónimo |
| `local_enable` | `YES` | Permite iniciar sesión a los usuarios locales del sistema (`ftp_ayepes`) |
| `write_enable` | `YES` | Permite comandos de escritura: `STOR` (subir), `DELE`, `MKD`... |
| `local_umask` | `022` | Los ficheros subidos quedan con permisos `644` |
| `ftpd_banner` | `Servidor FTP de Ana Yepes Campillo (ayepes)` | Mensaje de la respuesta `220` al conectar |
| `connect_from_port_20` | `YES` | En modo activo, el servidor abre la conexión de datos desde el puerto 20 |
| `pasv_enable` | `YES` | Habilita el modo pasivo |
| `pasv_min_port` / `pasv_max_port` | `40000` / `40100` | Rango de puertos de datos pasivos, el mismo abierto en el Security Group |
| `pasv_address` | IP pública de la EC2 | IP que se anuncia en la respuesta `227`, en lugar de la IP privada |
| `listen_ipv6` | `YES` | Modo standalone escuchando en IPv4 e IPv6 |

Validación antes de reiniciar: sin finales CRLF ni espacios al final de línea, que hacen fallar a vsftpd.

```bash
grep -c $'\r' /etc/vsftpd.conf      # 0
grep -n ' $' /etc/vsftpd.conf       # sin salida
sudo systemctl restart vsftpd
curl -sv --max-time 5 ftp://127.0.0.1/ 2>&1 | grep '^< 220'
```

![VSFTPD configurado](capturas/08-vsftpd-configurado.png)

## 8. Pruebas realizadas

### 8.1 FileZilla en modo pasivo

Configuración del sitio: protocolo FTP, servidor `100.31.251.198`, puerto 21, *Usar sólo FTP plano (inseguro)*, modo de acceso Normal, usuario `ftp_ayepes` y modo de transferencia **Pasivo**.

Operaciones:
- Listado de `/home/ftp_ayepes`.
- Subida de `prueba_ayepes.txt`.
- Descarga de `desde_servidor_ayepes.txt` (guardado en `evidencias/`).

En el registro se ve el banner `220 Servidor FTP de Ana Yepes Campillo (ayepes)` y la respuesta `227 Entering Passive Mode (...)` con la IP pública y un puerto del rango 40000-40100.

![FileZilla pasivo](capturas/04-filezilla-pasivo.png)

### 8.2 Cliente `ftp.exe` de Windows (modo activo)

```text
ftp 100.31.251.198
ls
put prueba_ayepes.txt
get prueba_ayepes.txt
bye
```

`ftp.exe` solo trabaja en modo activo. La autenticación funcionó (`230 Login successful`), pero los comandos con canal de datos devolvieron `500 Illegal PORT command.` / `425`.

Causa: el PC está detrás del NAT del router, así que `ftp.exe` envía en el comando `PORT` su IP privada (192.168.x.x). vsftpd rechaza un `PORT` cuya IP no coincide con la de origen de la conexión de control (protección anti *FTP bounce*, `port_promiscuous=NO`). Aunque lo aceptara, no podría conectar a una IP privada a través de Internet. Esto demuestra por qué el modo pasivo es el adecuado para clientes detrás de NAT o firewall.


![FTP CLI](capturas/05-ftp-cli.png)

### 8.3 Modo activo desde el propio servidor (prueba complementaria)

Para comprobar que vsftpd sí soporta el modo activo, lo probé con `curl` en el propio servidor, sin NAT de por medio:

```bash
read -rs -p "Contraseña de ftp_ayepes: " P; echo
curl -sv --max-time 15 --ftp-port - -u "ftp_ayepes:$P" ftp://127.0.0.1/ 2>&1 | grep -v PASS | grep -E '^[<>]|desde_servidor'
unset P
```

Resultado: `EPRT` → `200 EPRT command successful` → `150 Here comes the directory listing` → `226 Directory send OK`. La línea `PASS` se filtra para que la contraseña no aparezca en pantalla.

![FTP activo en el servidor](capturas/09-ftp-activo-servidor.png)

### 8.4 SFTP por línea de comandos y exportación de evidencias

En el servidor se generó `estado_servidor.txt` (fecha, hostname, usuario y grupo, puertos en escucha y estado de vsftpd). Después, desde la carpeta de la práctica:

```powershell
sftp -i "$env:USERPROFILE\.ssh\vockey.pem" ubuntu@100.31.251.198
```

```text
get /etc/vsftpd.conf config/vsftpd.conf
get /home/ubuntu/estado_servidor.txt evidencias/estado_servidor.txt
put evidencias/prueba_ayepes.txt /home/ubuntu/prueba_ayepes_sftp.txt
ls -l /home/ubuntu
bye
```

SFTP usa el usuario `ubuntu` con autenticación por clave, porque las AMI de Ubuntu en EC2 desactivan el acceso SSH por contraseña.

![SFTP CLI](capturas/06-sftp.png)

### 8.5 SFTP en FileZilla (prueba complementaria)

Protocolo SFTP, puerto 22, usuario `ubuntu`, modo de acceso *Archivo de claves* con la clave guardada fuera del repositorio. Al conectar, FileZilla pide confirmar la huella de la clave de host del servidor.

![FileZilla SFTP](capturas/10-filezilla-sftp.png)

## 9. Comparativa FTP vs SFTP (Tarea 10)

**1. ¿Qué protocolo cifra tanto las credenciales como los datos transferidos?**

**SFTP.** Funciona dentro de un túnel SSH, de modo que el usuario, la contraseña o clave, los comandos y el contenido de los ficheros viajan cifrados y con control de integridad. FTP tradicional lo envía todo en texto plano. Para cifrar FTP habría que usar FTPS (FTP sobre TLS), que es un protocolo distinto.

**2. ¿Sobre qué servicio y puerto funciona SFTP por defecto?**

Sobre el servicio **SSH** (OpenSSH, demonio `sshd`), como subsistema `sftp`, en el puerto **TCP 22**. Usa una sola conexión para control y datos, así que no necesita puertos adicionales.

**3. ¿Qué riesgos de seguridad presenta el uso de FTP tradicional?**

- **Credenciales en claro:** quien capture el tráfico (por ejemplo con Wireshark en una wifi pública) ve el `USER` y el `PASS`. Además, son las credenciales de un usuario real del sistema.
- **Datos en claro:** el contenido de los ficheros puede leerse.
- **Sin integridad:** un atacante en medio puede modificar los ficheros sin que se detecte.
- **Sin autenticación del servidor:** no hay huella de clave de host, así que el cliente no sabe si habla con el servidor legítimo.
- **Superficie de ataque mayor:** se abren el puerto 21 y un rango de puertos pasivos.
- **Ataques de fuerza bruta** contra el puerto 21, sobre todo si se abre a `0.0.0.0/0`.
- **Riesgos de configuración:** acceso anónimo con escritura, o usuarios con acceso a todo el árbol de directorios si no se enjaulan (`chroot`).
- **Ataques *FTP bounce*** mediante el comando `PORT`, si el servidor no lo limita.

**4. ¿Qué diferencias técnicas hay entre el modo activo y el pasivo, y por qué el pasivo requiere `pasv_address` en AWS EC2?**

| | Modo activo | Modo pasivo |
|---|---|---|
| Comando | El cliente envía `PORT`/`EPRT` con su IP y un puerto | El cliente envía `PASV`/`EPSV` |
| Quién abre la conexión de datos | El **servidor**, desde su puerto 20 hacia el cliente | El **cliente**, hacia un puerto del servidor (40000-40100) |
| Problema típico | Falla si el cliente está detrás de NAT o firewall (router doméstico, Firewall de Windows) | Hay que abrir el rango de puertos pasivos en el servidor y anunciar bien la IP |

En EC2 la instancia solo conoce su **IP privada** (172.31.x.x). La IP pública no está configurada en la interfaz de red: la traduce el *Internet Gateway* de AWS mediante NAT 1:1. Sin `pasv_address`, vsftpd respondería `227 Entering Passive Mode (172,31,...)` y el cliente intentaría conectar a una IP privada que no es alcanzable desde Internet, así que el listado fallaría. Con `pasv_address=100.31.251.198`, el `227` anuncia la IP pública y el cliente conecta a ella. Algunos clientes, como FileZilla, detectan una IP no enrutable y usan la del servidor, pero no se debe depender de eso.

**5. ¿Qué ventajas aporta SFTP frente a FTP en producción y en la nube?**

- Cifrado e integridad de credenciales y datos.
- Autenticación por **clave pública** (sin contraseñas que robar) y verificación de la huella del servidor.
- **Un solo puerto (22)**, ya abierto para administrar la máquina. Las reglas del Security Group son más simples y no hace falta abrir rangos pasivos.
- Funciona sin problemas a través de NAT y firewalls, y no depende de la IP pública: no hay que tocar `pasv_address` cada vez que cambia.
- No hay que mantener un servicio adicional (vsftpd): se reutiliza OpenSSH, que se actualiza con el sistema.
- Permite restringir usuarios con `ChrootDirectory` e `internal-sftp`, y reanudar transferencias.


## 11. Estructura del repositorio

```text
practica01-ftp-sftp-aws/
│
├── README.md
├── requisitos-practica01-ftp-sftp-aws.md
├── .gitignore
│
├── config/
│   └── vsftpd.conf
│
├── evidencias/
│   ├── estado_servidor.txt
│   ├── prueba_ayepes.txt
│   └── desde_servidor_ayepes.txt
│
├── docs/
│   └── arquitectura-practica01.jpg
│
└── capturas/
    ├── 01-ec2-security-group.png
    ├── 02-ssh-conectado.png
    ├── 03-usuarios-grupos.png
    ├── 04-filezilla-pasivo.png
    ├── 05-ftp-cli.png
    ├── 06-sftp.png
    ├── 07-vsftpd-instalado.png
    ├── 08-vsftpd-configurado.png
    ├── 09-ftp-activo-servidor.png
    ├── 10-filezilla-sftp.png
    └── 11-repositorio-github.png
```

## 12. Seguridad del repositorio

- La clave `vockey.pem` está en `C:\Users\<usuario>\.ssh\`, fuera del repositorio, con permisos solo de lectura para mi usuario (`icacls`).
- El `.gitignore` de la práctica excluye `*.pem`, `*.ppk`, `*.key` y `.env`.
- No hay contraseñas en el README, en las capturas ni en los ficheros de evidencia. En las pruebas con `curl` se filtra la línea `PASS`.

# 13. Problemas encontrados y soluciones

| # | Problema | Causa | Solución |
|---|---|---|---|
| 1 | AWS no dejaba crear el Security Group `sg-ftp-ayepes` | Los nombres que empiezan por `sg-` están reservados por AWS | Lo llamo `ftp-ayepes-sg` |
| 2 | `winget` no encontraba FileZilla | La web de FileZilla bloquea las descargas desde winget | Lo instalo a mano desde la web oficial (`filezilla-project.org`) |
| 3 | FileZilla no mostraba el banner `220` ni el `227` en el registro | Las versiones nuevas solo muestran un registro resumido | Abrí FileZilla con `$env:FZDEBUG = "1"` y puse el nivel de depuración en "1 - Advertencia" |


## 15. Conclusiones

- vsftpd se instala y configura fácilmente, pero en la nube el modo pasivo exige dos ajustes coordinados: abrir el rango de puertos en el Security Group y anunciar la IP pública con `pasv_address`, porque la instancia solo conoce su IP privada.
- El modo activo depende de que el servidor pueda conectar con el cliente, cosa que el NAT doméstico impide. Por eso, hoy el modo pasivo es el estándar para clientes en Internet.
- FTP transmite credenciales y datos en claro. Aunque limité el acceso a mi IP y desactivé el acceso anónimo, no es adecuado para producción.
- SFTP resuelve todos estos problemas con un único puerto, cifrado, integridad y autenticación por clave, reutilizando el servicio SSH que ya se usa para administrar la máquina. En la práctica fue además la herramienta para extraer la configuración y las evidencias del servidor.
- Como mejoras: enjaular a los usuarios FTP en su home (`chroot_local_user=YES` con `allow_writeable_chroot=YES` o una carpeta de subida), usar FTPS si se necesita mantener FTP, o desactivar FTP y dejar solo SFTP restringido con `internal-sftp`.