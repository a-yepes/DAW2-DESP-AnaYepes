# Práctica 02 · Despliegue de Nextcloud sobre AWS EC2

## Objetivo

Desplegar un servicio web de almacenamiento y transferencia de archivos (**Nextcloud**) con base de datos **MariaDB**, usando **Docker Compose** sobre una instancia **AWS EC2** de AWS Academy. Después, administrar usuarios, grupos, archivos y comparticiones desde la interfaz web.


## Arquitectura

```text
Internet
   │
 Navegador  ──HTTP :80──►  AWS EC2 (Ubuntu 24.04, Security Group 22/80/443)
                              │
                         Docker Compose (red interna "backend")
                              ├── app : nextcloud:34-apache  (puerto 80 publicado)
                              └── db  : mariadb:11.4          (3306 solo en la red interna)
```

![Arquitectura](docs/arquitectura-practica02.jpg)

La base de datos **no publica ningún puerto** al exterior: solo Nextcloud la alcanza, por el nombre de servicio `db` dentro de la red de Compose. Los datos persisten en dos volúmenes nombrados: `nextcloud_data` (aplicación y ficheros) y `db_data` (base de datos).

---

## Infraestructura desplegada

| Elemento | Valor |
|---|---|
| Plataforma | AWS Academy (Learner Lab), región us-east-1 |
| Instancia | `ftp-ayepes` (reutilizada de la práctica 01), tipo `EC2` |
| Sistema | Ubuntu Server 24.04.5 LTS, 2 vCPU, 3,8 GiB RAM, disco de 6,8 GB |
| Acceso de administración | SSH con la clave del lab (`labsuser.pem`, fuera del repositorio) |
| Security Group | SSH 22, HTTP 80, HTTPS 443 (más las reglas FTP de la práctica 01) |
| Contenedores | Docker Engine 29.x + plugin Docker Compose |
| Acceso web | `http://IP_PUBLICA` |

![EC2](capturas/01-ec2-creada.png)

![Security Group](capturas/12-security-group.png)

Reglas de entrada configuradas:

```text
SSH     TCP     22     0.0.0.0/0
HTTP    TCP     80     0.0.0.0/0
HTTPS   TCP     443    0.0.0.0/0
```

> El puerto 443 se abre porque lo pide el enunciado, pero en esta práctica no hay certificado TLS. El acceso es por HTTP (ver Conclusiones).

---

## Docker Compose utilizado

`docker-compose.yml`:

```yaml
name: nextcloud-ayc

services:
  db:
    image: mariadb:11.4
    container_name: nextcloud-db
    restart: unless-stopped
    command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD:?Falta MARIADB_ROOT_PASSWORD en .env}
      MARIADB_DATABASE: ${MARIADB_DATABASE:-nextcloud}
      MARIADB_USER: ${MARIADB_USER:-nextcloud}
      MARIADB_PASSWORD: ${MARIADB_PASSWORD:?Falta MARIADB_PASSWORD en .env}
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s
    networks:
      - backend

  app:
    image: nextcloud:34-apache
    container_name: nextcloud-app
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "${NC_PORT:-80}:80"
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: ${MARIADB_DATABASE:-nextcloud}
      MYSQL_USER: ${MARIADB_USER:-nextcloud}
      MYSQL_PASSWORD: ${MARIADB_PASSWORD:?Falta MARIADB_PASSWORD en .env}
    volumes:
      - nextcloud_data:/var/www/html
    networks:
      - backend

volumes:
  db_data:
  nextcloud_data:

networks:
  backend:
```

Las contraseñas están en un fichero `.env` que **no se sube** (está en `.gitignore`). En el repositorio solo está la plantilla `.env.example`:

```dotenv
NC_PORT=8080
MARIADB_DATABASE=nextcloud
MARIADB_USER=nextcloud
MARIADB_ROOT_PASSWORD=cambia-esta-clave-root
MARIADB_PASSWORD=cambia-esta-clave-nextcloud
```

En el servidor, el `.env` se generó con contraseñas aleatorias que nunca se muestran por pantalla, y con permisos `600`:

```bash
cat > .env <<EOF
NC_PORT=80
MARIADB_DATABASE=nextcloud
MARIADB_USER=nextcloud
MARIADB_ROOT_PASSWORD=$(openssl rand -hex 24)
MARIADB_PASSWORD=$(openssl rand -hex 24)
EOF
chmod 600 .env
```

![Compose en el servidor](capturas/05-compose-nextcloud.png)

---

## Configuración realizada

### 1. Prueba en local (Windows + Docker Desktop)

Antes de desplegar en EC2 se validó y probó el compose en local:

```powershell
Copy-Item .env.example .env
docker compose config --quiet
docker compose up -d
docker compose ps
# http://localhost:8080 -> formulario de instalación de Nextcloud
docker compose down -v
Remove-Item .env
```

![Prueba local](capturas/11-prueba-local.png)

### 2. Acceso SSH a la instancia

```powershell
ssh -i "C:\Users\jvill\Downloads\labsuser.pem" ubuntu@IP_PUBLICA
```

```bash
hostname
uname -a
```

![SSH](capturas/02-ssh-ec2.png)

### 3. Instalación de Docker y Docker Compose

```bash
curl -fsSL https://get.docker.com | sh
docker --version
sudo systemctl is-active docker
docker compose version
```

El script oficial instala Docker Engine y el plugin `docker compose` (Compose v2+). El antiguo binario `docker-compose` (v1) está obsoleto y no se usa.

![Docker](capturas/03-docker-instalado.png)

![Compose](capturas/04-compose-instalado.png)

### 4. Subida del proyecto y despliegue

```powershell
# Desde Windows
scp -i "C:\Users\jvill\Downloads\labsuser.pem" docker-compose.yml ubuntu@IP_PUBLICA:/home/ubuntu/nextcloud/
```

```bash
# En el servidor
cd /home/ubuntu/nextcloud
sudo docker compose config --quiet && echo "COMPOSE OK"
sudo docker compose up -d
sudo docker compose ps
curl -sI http://localhost | head -n 1
```

![Despliegue](capturas/06-deploy-nextcloud.png)

### 5. Instalación web

Desde `http://IP_PUBLICA` se creó la cuenta de administración `admin-ayc`. La conexión con MariaDB ya estaba configurada por las variables `MYSQL_*`, así que el asistente no la pidió. Se omitió la instalación de apps recomendadas para ahorrar disco.

![Instalación](capturas/07-instalacion-nextcloud.png)

---

## Usuarios creados

Desde **Avatar → Cuentas**:

| Cuenta | Nombre mostrado | Grupo | Rol |
|---|---|---|---|
| `admin-ayc` | admin-ayc | admin | Administradora |
| `ana1` | Ana Yepes 1 | alumnos | Usuaria |
| `ana2` | Ana Yepes 2 | alumnos | Usuaria |

Comprobación desde la terminal:

```bash
sudo docker compose exec -u www-data app php occ user:list
sudo docker compose exec -u www-data app php occ group:list
```

Estas cuentas son usuarios **de la aplicación**, no del sistema operativo: no tienen shell ni acceso SSH a la instancia.

![Usuarios](capturas/08-usuarios.png)

---

## Gestión de archivos

Como `admin-ayc`, en **Archivos → Todos los archivos**, se creó esta estructura y se subió un fichero de prueba a cada carpeta:

```text
Documentacion/  -> prueba-documentacion.txt
Practica02/     -> prueba-practica02.txt
Backups/        -> prueba-backup.txt
```

![Ficheros](capturas/09-ficheros.png)

---

## Compartición

Sobre la carpeta `Practica02`:

| Tipo | Destino | Permisos / opciones |
|---|---|---|
| Interna | Usuaria `ana1` | Puede editar |
| Enlace público | Cualquiera con el enlace | Solo lectura, con fecha de caducidad |

![Compartir](capturas/10-compartir.png)

**Comprobación del enlace público** en una ventana de incógnito, sin iniciar sesión:

![Enlace público](capturas/13-enlace-publico.png)

**Comprobación como `ana1`**: la carpeta compartida aparece en sus Archivos.

![Login ana1](capturas/14-login-ana1.png)

---

## Análisis de la plataforma

### ¿Qué ventajas presenta Nextcloud frente a FTP?

- **Cliente:** FTP necesita un cliente específico y gestionar el modo activo/pasivo (con un rango de puertos que abrir en el firewall, como en la práctica 01). Nextcloud funciona con un navegador y un solo puerto web (80/443).
- **Seguridad:** FTP envía usuario y contraseña en texto claro. Nextcloud puede servirse por HTTPS con un solo certificado y además ofrece doble factor, bloqueo por fuerza bruta y control de sesiones.
- **Usuarios:** en FTP (vsftpd) los usuarios suelen ser cuentas del sistema o virtuales con configuración manual. En Nextcloud se gestionan desde la web, con grupos, cuotas y permisos por carpeta.
- **Funciones:** FTP solo sube y descarga. Nextcloud añade compartición con usuarios y enlaces, versionado, papelera, vista previa, búsqueda, sincronización con clientes de escritorio y móvil, y acceso WebDAV.

### ¿Qué ventajas presenta frente a SFTP?

SFTP sí cifra el tráfico (va sobre SSH), así que en seguridad del transporte se parece a Nextcloud con HTTPS. Las ventajas de Nextcloud son otras:

- **Cuentas:** cada usuario de SFTP es una cuenta del sistema operativo (o requiere `chroot` y una configuración cuidadosa de `sshd`). En Nextcloud las cuentas no dan acceso al servidor, lo que reduce la superficie de ataque.
- **Compartir:** SFTP no permite compartir con otros usuarios ni con externos sin tocar permisos del sistema de ficheros. Nextcloud lo hace con dos clics, con permisos, contraseña y caducidad.
- **Uso:** SFTP requiere un cliente (FileZilla, WinSCP, `sftp`) y conocimientos técnicos. Nextcloud es usable por cualquier persona desde el navegador o el móvil.
- **Extras:** versionado, papelera, sincronización y colaboración, que SFTP no ofrece.

SFTP sigue siendo mejor para automatizar transferencias entre servidores (scripts, copias de seguridad) y para administradores.

### ¿Qué aporta el acceso web?

- Acceso desde cualquier dispositivo y sistema operativo, sin instalar software.
- Interfaz visual con vista previa, búsqueda, arrastrar y soltar, y edición en línea (con apps).
- Un único punto de entrada por los puertos 80/443, que casi nunca están bloqueados en redes corporativas o educativas (a diferencia de 21 o 22).
- Administración centralizada desde el mismo panel: usuarios, grupos, cuotas, apps y registros.
- Integración con otros servicios mediante WebDAV y la API.

### ¿Qué ventajas aporta la gestión de usuarios?

- **Grupos:** permiten asignar permisos y comparticiones a colectivos (por ejemplo `alumnos`) en lugar de uno a uno.
- **Mínimo privilegio:** cada usuario ve solo sus archivos y lo que se comparte con él, con permisos de lectura o edición por recurso.
- **Independencia del sistema:** crear o borrar usuarios no afecta al servidor ni requiere `sudo`.
- **Control:** cuotas de espacio, deshabilitar cuentas, cerrar sesiones, doble factor y auditoría de actividad.
- **Escalabilidad:** puede conectarse a LDAP o Active Directory para usar las cuentas de la organización.


## Problemas encontrados y soluciones 

### 1. Puerto 8080 ocupado en la prueba local

Al ejecutar `docker compose up -d` en Windows, MariaDB arrancó (`healthy`), pero Nextcloud no porque el puerto 8080 del equipo lo estaba usando el contenedor `nginx_flask` de la práctica 03 del Tema 3:

```powershell
docker ps --format "table {{.Names}}\t{{.Ports}}"
# nginx_flask     0.0.0.0:8080->80/tcp
```

**Solución:** compruebo que el 8081 estaba libre y cambio solo el `.env` local (`NC_PORT=8081`).


### 2. `Select-String` con "Acceso denegado" en la revisión de seguridad

**Síntoma:** al buscar claves privadas antes del commit:

```text
Select-String : No se puede leer el archivo ...\capturas: Acceso denegado a la ruta de acceso
```

Con la ruta `practica02-nextcloud-aws\*`, `Select-String` intentaba leer las carpetas `capturas` y `docs` como si fueran ficheros, y no entraba en ellas.

**Solución:** pasar a `Select-String` solo ficheros, recorriendo las subcarpetas con `Get-ChildItem -Recurse -File`, y buscar aparte cualquier `.env`:

```powershell
Get-ChildItem "tema4-TransfArch\practica02-nextcloud-aws" -Recurse -File -Force | Select-String -Pattern "PRIVATE KEY" -List
Get-ChildItem "tema4-TransfArch\practica02-nextcloud-aws" -Recurse -Force -Filter ".env" | Select-Object FullName
```

Las dos órdenes no devolvieron nada: no hay claves ni `.env` en la carpeta.

## Conclusiones

- Con Docker Compose, un servicio completo de archivos (aplicación web + base de datos) se describe en un solo fichero de unas 50 líneas y se despliega con un comando. El **mismo fichero** funcionó en Windows (Docker Desktop) y en Ubuntu (EC2) cambiando solo el `.env`.
- Probar en local antes de desplegar ayudó a detectar errores sin depender del servidor.
- Separar los secretos en `.env` (fuera del repositorio, con contraseñas aleatorias y permisos `600`) y publicar solo `.env.example` permite compartir la configuración sin exponer credenciales.
- El `healthcheck` de MariaDB con `depends_on: service_healthy` evita que Nextcloud intente conectarse a una base de datos que aún no está lista.
- Frente a FTP y SFTP (práctica 01), Nextcloud ofrece una experiencia mucho más completa para usuarios finales: acceso web, usuarios y grupos de aplicación, compartición con permisos y enlaces públicos.
- **Limitación:** este despliegue usa **HTTP sin cifrar**, así que las credenciales viajan en claro. En producción habría que añadir HTTPS, por ejemplo con un proxy inverso (Nginx o Traefik) y un certificado de Let's Encrypt sobre un dominio, o con la imagen Nextcloud AIO. También harían falta una IP elástica y copias de seguridad de los volúmenes.

---

## Estructura del repositorio

```text
practica02-nextcloud-aws/
│
├── README.md
├── requisitos-practica02-nextcloud-mariadb.md
├── docker-compose.yml
├── .env.example
├── .gitignore
│
├── docs/
│   └── arquitectura-practica02.jpg
│
└── capturas/
    ├── 01-ec2-creada.png
    ├── 02-ssh-ec2.png
    ├── 03-docker-instalado.png
    ├── 04-compose-instalado.png
    ├── 05-compose-nextcloud.png
    ├── 06-deploy-nextcloud.png
    ├── 07-instalacion-nextcloud.png
    ├── 08-usuarios.png
    ├── 09-ficheros.png
    ├── 10-compartir.png
    ├── 11-prueba-local.png
    ├── 12-security-group.png
    ├── 13-enlace-publico.png
    ├── 14-login-ana1.png
    └── 15-github-repo.png
```

> `.env` (contraseñas reales) y `labsuser.pem` no están en el repositorio por seguridad.