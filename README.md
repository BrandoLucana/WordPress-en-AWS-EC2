# 🚀 Despliegue de WordPress en AWS EC2

## 📝 Descripción del proyecto

Este proyecto consiste en el despliegue completo de un servidor web WordPress en la nube utilizando **Amazon Web Services (AWS EC2)**. Se configuró un servidor LAMP (Linux, Apache, MariaDB, PHP) y se implementó un sitio web funcional con páginas de inicio, nosotros y servicios.

## 👤 Estudiante

**Nombre:** Brando Jemith  
**Curso:** Despliegue de Aplicaciones Web

## 🌐 Tecnologías utilizadas

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| AWS EC2 | t2.micro | Servidor en la nube |
| Ubuntu | 22.04.5 LTS | Sistema operativo |
| Apache | 2.4.52 | Servidor web |
| MariaDB | 10.6.23 | Base de datos |
| PHP | 8.1.2 | Lenguaje backend |
| WordPress | Última versión | CMS |
| UFW | 0.36.1 | Firewall |

## 📋 Pasos resumidos de implementación

### 1. Creación de instancia en AWS EC2
- Tipo: t2.micro
- SO: Ubuntu 22.04 LTS
- Puerto 22 (SSH), 80 (HTTP), 443 (HTTPS) abiertos

### 2. Conexión SSH
```bash

ssh -i "Clave-Word.pem" ubuntu@ec2-98-93-243-195.compute-1.amazonaws.com
### 3. Corrección de permisos de la clave SSH

```bash
chmod 400 "Clave-Word.pem"

Explicación:
Los permisos de la clave privada se cambian a 400 (solo lectura para el propietario) por seguridad.

4. Creación de usuario personalizado
sudo adduser brandojemith
sudo usermod -aG sudo brandojemith

Explicación:
Se crea el usuario brandojemith y se agrega al grupo sudo para permisos administrativos.

5. Configuración de SSH para el nuevo usuario
sudo mkdir -p /home/brandojemith/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/brandojemith/.ssh/
sudo chown -R brandojemith:brandojemith /home/brandojemith/.ssh
sudo chmod 700 /home/brandojemith/.ssh
sudo chmod 600 /home/brandojemith/.ssh/authorized_keys

Explicación:
Se copian las claves SSH del usuario ubuntu al nuevo usuario para permitir conexión directa.

6. Actualización del sistema
sudo apt update
sudo apt upgrade -y

Explicación:
Se actualizan los repositorios y paquetes del sistema.

7. Instalación del servidor web LAMP
sudo apt install apache2 mariadb-server php php-mysql php-curl php-gd php-mbstring php-xml php-zip php-soap php-intl libapache2-mod-php unzip -y

Explicación:

Apache2: Servidor web
MariaDB: Base de datos
PHP 8.1: Lenguaje backend con extensiones necesarias para WordPress
8. Verificación de servicios
sudo systemctl status apache2 --no-pager
sudo systemctl status mariadb --no-pager

Explicación:
Se verifica que Apache y MariaDB estén activos y funcionando.

9. Configuración de seguridad de MariaDB
sudo mysql_secure_installation

Explicación:
Se configura la seguridad de MariaDB:

Se eliminan usuarios anónimos
Se deshabilita el login remoto de root
Se elimina la base de datos de prueba

Respuestas aplicadas:

Pregunta	Respuesta
Enter current password for root	Enter (vacío)
Switch to unix_socket authentication	n
Change the root password	n
Remove anonymous users	Y
Disallow root login remotely	Y
Remove test database	Y
Reload privilege tables	Y
10. Creación de base de datos para WordPress
sudo mysql -u root -p
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'TuContraseñaFuerte123!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

Se crea la base de datos wordpress
Se crea el usuario wpuser
Se asignan privilegios completos
11. Configuración de Apache para WordPress
sudo nano /etc/apache2/sites-available/000-default.conf
<Directory /var/www/html/>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
sudo systemctl restart apache2

Se habilita el uso de .htaccess y se reinicia Apache.

12. Descarga e instalación de WordPress
cd /var/www/html
sudo wget https://wordpress.org/latest.tar.gz
sudo tar -xzf latest.tar.gz
sudo rsync -av wordpress/ ./
sudo rm -rf wordpress latest.tar.gz

Se descarga WordPress, se descomprime y se mueve a la raíz del servidor.

13. Configuración de permisos
sudo chown -R www-data:www-data /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;

Propietario: www-data
Directorios: 755
Archivos: 644
14. Configuración de wp-config.php
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
define('DB_NAME', 'wordpress');
define('DB_USER', 'wpuser');
define('DB_PASSWORD', 'TuContraseñaFuerte123!');
define('DB_HOST', 'localhost');

Explicación:
Se configuran las credenciales de la base de datos.

15. Eliminación de página por defecto de Apache
sudo rm /var/www/html/index.html
sudo systemctl restart apache2

Explicación:
Se elimina la página por defecto para que cargue WordPress.

16. Configuración de firewall UFW
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw --force enable
sudo ufw status

Explicación:
Se permite solo el tráfico necesario:

22 (SSH)
80 (HTTP)
443 (HTTPS)

Salida esperada:

Status: active
To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443                        ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
443 (v6)                   ALLOW       Anywhere (v6)

17. Instalación de WordPress desde el navegador
URL: http://ec2-98-93-243-195.compute-1.amazonaws.com

ESO ES TODO POR LA INSTALCION DE WORDSPRESS
