# Práctica 1.11: Arquitectura LAMP con balanceador de carga y almacenamiento compartido NFS

## Introducción y Objetivos

El objetivo de esta práctica es automatizar el despliegue de un sitio web **WordPress** sobre una **arquitectura LAMP en cuatro niveles con balanceo de carga y almacenamiento compartido**, repartiendo los servicios en **cinco máquinas independientes**, publicada en Internet con un certificado **SSL/TLS de Let's Encrypt**.

Todo el proceso se realiza mediante **scripts de Bash**, sin intervención manual ni asistentes web:

* **Balanceador de carga**: servidor **Nginx** que recibe todo el tráfico de Internet, emite el certificado SSL/TLS con **Let's Encrypt** y reparte las peticiones entre los dos frontends.

* **Frontend 1 y Frontend 2**: servidores web con **Apache** y **PHP**. Ambos sirven el mismo WordPress, que reside en un directorio compartido por **NFS**, instalado mediante **WP-CLI**.

* **Servidor NFS**: máquina que almacena el directorio `/var/www/html` (código de WordPress, temas, plugins y archivos subidos) y lo exporta a los frontends.

* **Backend**: servidor de base de datos con **MySQL**. No es accesible desde Internet; únicamente recibe conexiones de los frontends.

Respecto a la práctica 1.10, la novedad es el **servidor NFS**. Antes cada frontend tenía su propia copia local de WordPress, por lo que los archivos subidos, los plugins o los temas podían quedar desincronizados. Ahora los dos frontends **montan el mismo directorio remoto**, de modo que cualquier cambio hecho desde uno es visible al instante en el otro.

## Arquitectura

```
                       Internet
                          │
                   80 (HTTP) / 443 (HTTPS)
                          │
               ┌──────────▼───────────┐
               │    LOAD BALANCER     │
               │  Nginx + Certbot/SSL │
               └─────┬──────────┬─────┘
                     │ 80       │ 80
          ┌──────────▼───┐  ┌───▼──────────┐
          │  FRONTEND 1  │  │  FRONTEND 2  │
          │ Apache + PHP │  │ Apache + PHP │
          │ cliente NFS  │  │ cliente NFS  │
          └───┬───────┬──┘  └──┬────────┬──┘
              │       │        │        │
              │       └───┬────┘        │
              │           │ 2049 (NFS)  │
              │   ┌───────▼────────┐    │
              │   │   NFS SERVER   │    │
              │   │ /var/www/html  │    │
              │   └────────────────┘    │
              │ 3306 (MySQL)            │ 3306 (MySQL)
              └──────────┬──────────────┘
                ┌────────▼─────────┐
                │     BACKEND      │
                │   MySQL Server   │
                └──────────────────┘
```

## Requisitos Previos

Antes de ejecutar los scripts se debe cumplir lo siguiente:

1. **Cinco máquinas** con sistema operativo basado en **Ubuntu** y acceso a privilegios de superusuario (`sudo`): balanceador, frontend 1, frontend 2, servidor NFS y backend.

2. Un nombre de **dominio apuntando a la dirección IP pública del balanceador** (Let's Encrypt lo valida al emitir el certificado).

3. **Cortafuegos / grupos de seguridad** configurados así:

   | Máquina           | Puerto       | Origen                            |
   |-------------------|--------------|-----------------------------------|
   | Load Balancer     | 80 (HTTP)    | Cualquiera (`0.0.0.0/0`)          |
   | Load Balancer     | 443 (HTTPS)  | Cualquiera (`0.0.0.0/0`)          |
   | Frontend 1 y 2    | 80 (HTTP)    | **Solo la IP del balanceador**    |
   | Servidor NFS      | 2049 (NFS)   | **Solo las IPs de los frontends** |
   | Backend           | 3306 (MySQL) | **Solo las IPs de los frontends** |

4. **Conectividad entre las máquinas**: el balanceador debe alcanzar a los frontends por el puerto 80; los frontends, al servidor NFS por el 2049 y al backend por el 3306.

5. El repositorio clonado en **todas las máquinas**.

## Estructura del Repositorio

```
.
├── conf/
│   ├── 000-default.conf                    # VirtualHost base para peticiones HTTP (frontends)
│   ├── load-balancer.conf.template         # Plantilla de Nginx para el balanceador
│   └── virtualhost.conf.template           # Plantilla de VirtualHost de Apache
├── .gitignore                              # Exclusión de archivos sensibles (.env)
├── .htaccess/
│   └── .htaccess                           # Reglas de reescritura para permalinks
├── nfs/
│   └── exports.template                    # Plantilla de /etc/exports para el servidor NFS
├── php/
│   └── index.php                           # Comprobación del motor PHP (phpinfo)
├── README.md                               # Documentación técnica del proyecto
├── screenshots/                            # Evidencias visuales del funcionamiento
│   ├── backend_deploy-wordpress.png
│   ├── backend_install-lamp.png
│   ├── certificate.png
│   ├── frontend-1&2-deploy-wordpress.png
│   ├── frontend-1&2_install-lamp.png
│   ├── frontend-1&2_setup-nfs-client.png
│   ├── load-balancer_install-load-balancer.png
│   ├── load-balancer_setup-letsencrypt-cert.png
│   ├── nfs-test.png
│   ├── nfs_setup-nfs-server.png
│   ├── web-load-balancer.png
│   └── web-secreto.png
└── scripts/
    ├── .env.example                        # Plantilla de variables de entorno
    ├── install_lamp_frontend.sh            # [FRONTEND 1 y 2]: Instalación de Apache + PHP
    ├── install_lamp_backend.sh             # [BACKEND]:        Instalación de MySQL
    ├── install_load-balancer.sh            # [LOAD BALANCER]:  Instalación y configuración de Nginx
    ├── setup_letsencrypt_certificate.sh    # [LOAD BALANCER]:  Certificado SSL con Certbot
    ├── setup_nfs_server.sh                 # [NFS SERVER]:     Instalación y configuración del servidor NFS
    ├── setup_nfs_client.sh                 # [FRONTEND 1 y 2]: Montaje del directorio compartido
    ├── deploy_wordpress-backend.sh         # [BACKEND]:        Creación de la BD y el usuario de WordPress
    └── deploy_wordpress-frontend.sh        # [FRONTEND 1 y 2]: Despliegue automatizado con WP-CLI
```

## Resumen del Orden de Ejecución

El orden es importante. Primero se aprovisionan las máquinas con su software base (frontends, backend y balanceador con su certificado). Después se configura el almacenamiento compartido: el servidor NFS debe estar listo **antes** de que los frontends monten el directorio. Por último se despliega WordPress: la base de datos debe existir **antes** de instalar WordPress, y el montaje NFS debe estar hecho **antes** de descargarlo, para que los archivos se escriban en el directorio compartido y no en el disco local.

| Paso | Máquina          | Script                             | Qué hace                                                    |
|------|------------------|------------------------------------|-------------------------------------------------------------|
| 0    | Todas            | `.env`                             | Configuración de variables de entorno                       |
| 1    | Frontend 1 y 2   | `install_lamp_frontend.sh`         | Instala Apache, PHP y módulos                               |
| 2    | Backend          | `install_lamp_backend.sh`          | Instala MySQL y lo expone a la red                          |
| 3    | Load Balancer    | `install_load-balancer.sh`         | Instala Nginx y configura el reparto de carga               |
| 4    | Load Balancer    | `setup_letsencrypt_certificate.sh` | Solicita el certificado SSL con Certbot                     |
| 5    | Servidor NFS     | `setup_nfs_server.sh`              | Instala el servidor NFS y exporta `/var/www/html`           |
| 6    | Frontend 1 y 2   | `setup_nfs_client.sh`              | Monta el directorio compartido del NFS                      |
| 7    | Backend          | `deploy_wordpress-backend.sh`      | Crea la base de datos y el usuario                          |
| 8    | Frontend 1 y 2   | `deploy_wordpress-frontend.sh`     | Instala WordPress con WP-CLI sobre el directorio compartido |

## Guía de Despliegue Paso a Paso

### Paso 0: Configuración de Variables de Entorno (en todas las máquinas)

Antes de lanzar la automatización es imprescindible crear el archivo `.env` en la carpeta `scripts/` a partir de la plantilla `.env.example`. Este archivo centraliza la configuración sensible para que los scripts no contengan contraseñas en duro. Está incluido en el `.gitignore`, por lo que nunca se sube al repositorio.

```
cd scripts/
cp .env.example .env
nano .env
```

Variables que utilizan los scripts:

| Variable                                                          | Descripción                                                                 |
|-------------------------------------------------------------------|-----------------------------------------------------------------------------|
| `LETS_ENCRYPT_DOMAIN`                                             | Dominio de la web (ej. `mi-dominio.com`).                                   |
| `LETS_ENCRYPT_EMAIL`                                              | Correo de contacto para Let's Encrypt.                                      |
| `WORDPRESS_DB_NAME`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD` | Credenciales de la base de datos de WordPress.                              |
| `WORDPRESS_DB_HOST`                                               | **IP privada del backend**. La usan los frontends para conectarse a MySQL.  |
| `IP_CLIENTE_MYSQL`                                                | IP desde la que se permite la conexión a MySQL (la de los frontends).       |
| `WORDPRESS_TITLE`                                                 | Título del sitio WordPress.                                                 |
| `WORDPRESS_ADMIN_USER`, `WORDPRESS_ADMIN_PASSWORD`, `WORDPRESS_ADMIN_EMAIL` | Credenciales del administrador de WordPress.                      |
| `WORDPRESS_LOGIN_URL`                                             | Slug de la URL secreta de login (ej. `secreto`).                            |
| `IP_FRONTEND_1`, `IP_FRONTEND_2`                                  | **IPs privadas de los frontends**. Las usa el balanceador para repartir el tráfico. |
| `FRONTED_NETWORK`                                                 | Red de los frontends con permiso para montar el NFS (ej. `10.0.1.0/24`).    |
| `NFS_SERVER_IP`                                                   | **IP privada del servidor NFS**. La usan los frontends para montarlo.       |

Ejemplo de `.env` (valores ficticios):

```
#Letsencrypt variables
LETS_ENCRYPT_DOMAIN=mi-dominio.com
LETS_ENCRYPT_EMAIL=admin@mi-dominio.com

#Wordpress
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wp_user
IP_CLIENTE_MYSQL=10.0.1.%
WORDPRESS_DB_PASSWORD=cambia_esta_contraseña
WORDPRESS_DB_HOST=10.0.2.10

WORDPRESS_TITLE="IAW"
WORDPRESS_ADMIN_USER=admin
WORDPRESS_ADMIN_PASSWORD=cambia_esta_contraseña
WORDPRESS_ADMIN_EMAIL="admin@mi-dominio.com"
WORDPRESS_LOGIN_URL=secreto

IP_FRONTEND_1=10.0.1.11
IP_FRONTEND_2=10.0.1.12
FRONTED_NETWORK=10.0.1.0/24

NFS_SERVER_IP=10.0.3.10
```

### Paso 1: Instalación de Apache y PHP en los Frontends (`scripts/install_lamp_frontend.sh`)

Este script se ejecuta **en ambos frontends**. Instala Apache y PHP, habilita `mod_rewrite` y copia el VirtualHost inicial y el `index.php` de comprobación.

```bash
#!/bin/bash
set -ex

#Actualizar repositorios
apt update

#Instalamos apache
sudo apt install apache2 -y

#Copiamos el archivo de configuracion de Apache
cp ../conf/000-default.conf /etc/apache2/sites-available/

#Habilitamos el modulo de escritura de Apache
sudo a2enmod rewrite

#Instalamos PHP
sudo apt install php libapache2-mod-php php-mysql php-zip -y

#Reiniciamos el servicio de Apache para aplicar los cambios
systemctl restart apache2

#Copiamos el archivo index.php a la carpeta raiz del servidor web
cp ../php/index.php /var/www/html

#Cambiamos el propietario y el grupo de la carpeta /var/www/html a www-data
sudo chown -R www-data:www-data /var/www/html
```

Se instala `php-mysql` porque es la extensión que permite a PHP conectarse al servidor MySQL **remoto** del backend; en estas máquinas **no** se instala MySQL Server. `mod_rewrite` es necesario para los permalinks de WordPress.

### Paso 2: Instalación de MySQL en el Backend (`scripts/install_lamp_backend.sh`)

Este script aprovisiona el servidor de base de datos: instala MySQL Server y lo configura para aceptar conexiones desde otras máquinas.

```bash
#!/bin/bash
set -ex

#Actualizar repositorios
apt update

#Instalamos el sistema gestor de bases de datos MySQL
sudo apt install mysql-server -y

# Configuramos MySQL para que se pueda acceder desde cualquier host
sudo sed -i "s/127.0.0.1/0.0.0.0/" /etc/mysql/mysql.conf.d/mysqld.cnf

#  Reiniciamos el servicio de MySQL para que los cambios surtan efecto
sudo systemctl restart mysql
```

Por defecto, MySQL solo escucha en `127.0.0.1`, por lo que rechazaría las conexiones de los frontends. El `sed` modifica `mysqld.cnf` para que escuche en todas las interfaces. La seguridad se mantiene en dos capas: el **cortafuegos** (puerto 3306 abierto solo para los frontends) y el **usuario de MySQL**, ligado a la IP de origen permitida (Paso 7).

### Paso 3: Instalación del Balanceador de Carga (`scripts/install_load-balancer.sh`)

Este script aprovisiona el balanceador: instala **Nginx** y genera su configuración a partir de la plantilla.

```bash
#!/bin/bash
set -exu

#Habilitamos la exportación automática de variables de entorno
set -a

#Importamos el archivo de variables
source .env

#Actualizamos los paqeutes
apt update

#Instalamos Nginx
apt install nginx -y


# Deshabilitamos el sitio por defecto (si sigue habilitado)
if [ -L /etc/nginx/sites-enabled/default ]; then
    unlink /etc/nginx/sites-enabled/default
fi

# Reemplazamos las variables de entorno en el archivo de configuración del balanceador de carga
envsubst '${IP_FRONTEND_1} ${IP_FRONTEND_2} ${LETS_ENCRYPT_DOMAIN}' < ../conf/load-balancer.conf.template > /etc/nginx/sites-available/${LETS_ENCRYPT_DOMAIN}.conf

# Habilitamos nuestro sitio (-f sobreescribe si ya existe)
ln -sf /etc/nginx/sites-available/${LETS_ENCRYPT_DOMAIN}.conf /etc/nginx/sites-enabled/${LETS_ENCRYPT_DOMAIN}.conf

systemctl restart nginx
```

La plantilla `conf/load-balancer.conf.template` utilizada es la siguiente:

```nginx
upstream frontend_servers {
    server ${IP_FRONTEND_1};
    server ${IP_FRONTEND_2};
}

server {
    listen 80;
    server_name ${LETS_ENCRYPT_DOMAIN};

    location / {
        proxy_pass http://frontend_servers;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Nginx actúa como **proxy inverso** y reparte las peticiones entre los dos frontends (por defecto, en round-robin). Se indican explícitamente las variables a sustituir en `envsubst` para que **no toque** las variables propias de Nginx como `$host` o `$remote_addr`.

### Paso 4: Emisión del Certificado SSL en el Balanceador (`scripts/setup_letsencrypt_certificate.sh`)

Con el balanceador ya funcionando, se solicita a **Let's Encrypt** el certificado a través del cliente oficial **Certbot**.

```bash
#!/bin/bash
set -exu

set -a
source .env

#Realizamos la instalación y actualización de snapd
sudo snap install core
sudo snap refresh core

#Eliminamos si existe la versión anterior de Certbot
sudo apt remove certbot -y

#Instalamos el cliente de Certbot
sudo snap install --classic certbot

#Creamos un alias para el comando certbot
sudo ln -fs /snap/bin/certbot /usr/bin/certbot

#Ejecutamos el comando para obtener el certificado SSL de Let's Encrypt
sudo certbot --nginx -m $LETS_ENCRYPT_EMAIL --agree-tos --no-eff-email -d $LETS_ENCRYPT_DOMAIN --non-interactive
```

Como el punto de entrada es el balanceador, el certificado se instala **únicamente en esta máquina**; los frontends solo reciben tráfico HTTP interno. El plugin `--nginx` de Certbot modifica automáticamente la configuración de Nginx para activar HTTPS y redirigir el tráfico HTTP, y `--non-interactive` permite emitir el certificado sin confirmaciones manuales.

### Paso 5: Configuración del Servidor NFS (`scripts/setup_nfs_server.sh`)

Este script se ejecuta **en la máquina NFS**: instala el servidor, crea el directorio a compartir y lo exporta a los frontends.

```bash
#!/bin/bash
set -exu

#Importamos las variables de entorno
source .env

#Actualizamos el sistema
apt update -y

# Instalamos el servidor NFS
apt install -y nfs-kernel-server

# Creamos el directorio que vamos a compartir
mkdir -p /var/www/html

# Configuramos los permisos del directorio compartido
sudo chown nobody:nogroup /var/www/html

# Configuramos el archivo de exportación de NFS
envsubst '${FRONTED_NETWORK}' < ../nfs/exports.template > /etc/exports

# Reiniciamos el servicio NFS para aplicar los cambios
systemctl restart nfs-kernel-server
```

La plantilla `nfs/exports.template` es:

```
/var/www/html ${FRONTED_NETWORK}(rw,sync,no_root_squash,no_subtree_check)
```

Significado de las opciones:

* `rw`: los frontends pueden **leer y escribir** (necesario para instalar WordPress y subir archivos).
* `sync`: las escrituras se confirman solo cuando están guardadas en disco, evitando pérdida de datos.
* `no_root_squash`: el usuario `root` de los clientes conserva sus privilegios. Es necesario porque los scripts de los frontends se ejecutan con `sudo` y deben poder cambiar el propietario de los archivos (`chown www-data`).
* `no_subtree_check`: desactiva la comprobación de subárboles, mejorando la fiabilidad y el rendimiento.

Solo la red indicada en `FRONTED_NETWORK` puede montar el directorio, lo que, junto con el cortafuegos (puerto 2049 abierto solo para los frontends), evita accesos no autorizados.

### Paso 6: Configuración del Cliente NFS en los Frontends (`scripts/setup_nfs_client.sh`)

Este script se ejecuta **en ambos frontends**: monta el directorio compartido del servidor NFS sobre `/var/www/html`.

```bash
#!/bin/bash
set -exu

# Importamos las variables de entorno
source .env
# Actualizamos el sistema
apt update -y

# Instalamos el cliente NFS
apt install -y nfs-common

# Montamos el directorio compartido del servidor NFS en el cliente
mount ${NFS_SERVER_IP}:/var/www/html /var/www/html

# Configuramos el montaje automático del directorio compartido en el arranque del sistema
echo "${NFS_SERVER_IP}:/var/www/html /var/www/html nfs defaults 0 0" >> /etc/fstab
```

A partir de este momento, lo que Apache sirve **ya no es el contenido del disco local**, sino el del servidor NFS, idéntico para ambos frontends. La línea añadida a `/etc/fstab` hace que el montaje sea **persistente** tras reiniciar. Este paso debe ejecutarse **antes** del despliegue de WordPress, para que WP-CLI escriba directamente sobre el directorio compartido. El montaje puede comprobarse con `df -h` o `mount | grep nfs`.

### Paso 7: Creación de la Base de Datos en el Backend (`scripts/deploy_wordpress-backend.sh`)

Este script prepara en MySQL todo lo que WordPress necesita: la base de datos y un usuario dedicado.

```bash
#!/bin/bash
set -exu

# Importamos los archivos .env
source .env

# Creamos la base de datos para WordPress
mysql -u root -e "DROP DATABASE IF EXISTS $WORDPRESS_DB_NAME"
mysql -u root -e "CREATE DATABASE $WORDPRESS_DB_NAME"
mysql -u root -e "DROP USER IF EXISTS $WORDPRESS_DB_USER@'$IP_CLIENTE_MYSQL'"
mysql -u root -e "CREATE USER $WORDPRESS_DB_USER@'$IP_CLIENTE_MYSQL' IDENTIFIED BY '$WORDPRESS_DB_PASSWORD'"
mysql -u root -e "GRANT ALL PRIVILEGES ON $WORDPRESS_DB_NAME.* TO $WORDPRESS_DB_USER@'$IP_CLIENTE_MYSQL'"
```

El usuario se crea como `usuario@IP_CLIENTE_MYSQL`, es decir, **solo puede conectarse desde la IP permitida**. Los `DROP ... IF EXISTS` hacen el script **idempotente**: puede relanzarse tantas veces como haga falta y siempre deja el entorno limpio. Los privilegios se limitan a `$WORDPRESS_DB_NAME.*`, siguiendo el principio de mínimo privilegio.

### Paso 8: Despliegue de WordPress con WP-CLI en los Frontends (`scripts/deploy_wordpress-frontend.sh`)

Este es el script central de la práctica. En lugar de instalar WordPress descargando un zip y rellenando formularios web, se usa **WP-CLI** para automatizar todo el proceso.

```bash
#!/bin/bash
set -ex

# Importamos los archivos .env
source .env

# Eliminamos descargas previas de wpcli
rm -f /tmp/wp-cli.*

# Descargamos wpcli
wget https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar -P /tmp

# Asignamos permisos de ejecucion a wpcli
chmod +x /tmp/wp-cli.phar

# Movemos wpcli a /usr/local/bin para que sea accesible globalmente
mv /tmp/wp-cli.phar /usr/local/bin/wp

# Eliminamos instalaciones previas de wordpress
rm -rf /var/www/html/*

# Descargamos el codigo fuente
wp core download \
  --path=/var/www/html \
  --allow-root

# Creamos el archivo de configuracion de WordPress
wp config create \
  --dbname=$WORDPRESS_DB_NAME \
  --dbuser=$WORDPRESS_DB_USER \
  --dbpass=$WORDPRESS_DB_PASSWORD \
  --dbhost=$WORDPRESS_DB_HOST \
  --path=/var/www/html \
  --allow-root

# Instalamos WordPress
wp core install \
  --url=$LETS_ENCRYPT_DOMAIN \
  --title="IAW" \
  --admin_user=$WORDPRESS_ADMIN_USER \
  --admin_password=$WORDPRESS_ADMIN_PASSWORD \
  --admin_email=$WORDPRESS_ADMIN_EMAIL \
  --path=/var/www/html \
  --allow-root  

  #Configuramos los enlaces permanentes
  wp rewrite structure '/%postname%/' \
  --path=/var/www/html \
  --allow-root

# Instalamos el plugin WPS Hide Login
wp plugin install wps-hide-login --activate --path=/var/www/html --allow-root

# Actualizamos la URL de inicio de sesión de WordPress
wp option update whl_page "$WORDPRESS_LOGIN_URL" --path=/var/www/html --allow-root

#Instalar un theme
wp theme install saaslauncher --activate --path=/var/www/html --allow-root

#Instalar un plugin
 wp plugin install resolai-ai-customer-support --activate --path=/var/www/html/ --allow-root

#Copiamos el archivo .htaccess
cp ../.htaccess/.htaccess /var/www/html/

# Configuramos la variable $_SERVER['HTTPS'] para que WordPress funcione correctamente con HTTPS
sed -i "/DB_COLLATE/a \$_SERVER\['HTTPS'\] = 'on';" /var/www/html/wp-config.php

# Asignamos los permisos correctos a los archivos de WordPress
chown -R www-data:www-data /var/www/html
```

Puntos clave del script:

* **Base de datos compartida**: `wp config create` usa `--dbhost=$WORDPRESS_DB_HOST`, que apunta a la IP del backend en lugar de `localhost`, de modo que **ambos frontends comparten la misma base de datos**. Por eso es obligatorio haber ejecutado antes el Paso 7.
* **Archivos compartidos**: como `/var/www/html` es el directorio montado por NFS (Paso 6), **WordPress se instala una sola vez en el servidor NFS y ambos frontends lo ven**, sin necesidad de sincronizar archivos entre ellos. Al estar el directorio compartido, la instalación hecha desde un frontend queda disponible automáticamente en el otro, y ejecutar el script en ambos no supone ningún problema.
* **URL secreta de login**: el plugin **WPS Hide Login** oculta `/wp-admin` y `/wp-login.php`; el acceso al panel solo es posible mediante la ruta definida en `WORDPRESS_LOGIN_URL`.
* **Tema y plugin**: se instalan y activan el tema **SaaS Launcher** y el plugin **ResolAI AI Customer Support**.
* **HTTPS tras el balanceador**: se añade `$_SERVER['HTTPS'] = 'on'` al `wp-config.php`. El balanceador termina el HTTPS y reenvía el tráfico a los frontends por HTTP; sin esta línea WordPress no detectaría la conexión segura y generaría enlaces o redirecciones incorrectas.
* **Permisos**: al final todo el directorio pasa a pertenecer a `www-data:www-data`.

## Verificación y Evidencias de Funcionamiento

A continuación se detallan las verificaciones realizadas para asegurar que el despliegue automático ha concluido con éxito.

### 1. Ejecución Correcta de los Scripts

Capturas de la ejecución de cada script en su máquina correspondiente, en el orden seguido en el despliegue, sin errores de sintaxis ni fallos de conexión entre las máquinas.

**Paso 1: `install_lamp_frontend.sh` (Frontend 1 y 2)**

![](./screenshots/frontend-1&2_install-lamp.png)

**Paso 2: `install_lamp_backend.sh` (Backend)**

![](./screenshots/backend_install-lamp.png)

**Paso 3: `install_load-balancer.sh` (Load Balancer)**

![](./screenshots/load-balancer_install-load-balancer.png)

**Paso 4: `setup_letsencrypt_certificate.sh` (Load Balancer)**

![](./screenshots/load-balancer_setup-letsencrypt-cert.png)

**Paso 5: `setup_nfs_server.sh` (Servidor NFS)**

![](./screenshots/nfs_setup-nfs-server.png)

**Paso 6: `setup_nfs_client.sh` (Frontend 1 y 2)**

![](./screenshots/frontend-1&2_setup-nfs-client.png)

**Paso 7: `deploy_wordpress-backend.sh` (Backend)**

![](./screenshots/backend_deploy-wordpress.png)

**Paso 8: `deploy_wordpress-frontend.sh` (Frontend 1 y 2)**

![](./screenshots/frontend-1&2-deploy-wordpress.png)

### 2. Validación del Almacenamiento Compartido NFS

Para comprobar que ambos frontends comparten el mismo directorio, se crea un archivo con `touch` desde un frontend y se verifica con `ls` que aparece en el otro.

![](./screenshots/nfs-test.png)

* El archivo creado en un frontend aparece inmediatamente en el otro, lo que demuestra que el almacenamiento es compartido.

### 3. Acceso al Sitio WordPress a través del Balanceador

Página principal del sitio desplegado, accediendo mediante el nombre de dominio configurado. La petición la atiende indistintamente cualquiera de los dos frontends, y el contenido es siempre el mismo porque ambos usan el mismo directorio NFS y la misma base de datos.

![](./screenshots/web-load-balancer.png)

### 4. Validación de la URL Secreta de Login

El panel de administración solo es accesible mediante la URL personalizada definida en `WORDPRESS_LOGIN_URL`, gracias al plugin **WPS Hide Login**.

![](./screenshots/web-secreto.png)

### 5. Validación de la Conexión Segura HTTPS/SSL

Inspección del certificado desde la barra del navegador, comprobando la entidad emisora.

![](./screenshots/certificate.png)

* El protocolo HTTPS funciona correctamente, la conexión está cifrada entre el cliente y el balanceador y el certificado ha sido emitido por una CA válida (Let's Encrypt).