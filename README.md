# Instalación manual de Redmine 6.1 en Ubuntu con Ruby, rbenv, MariaDB y Passenger

Este proyecto forma parte de mi formación en el Bootcamp de Ciberseguridad Full Stack de KeepCoding.  
Aquí realizo una **instalación manual completa** de Redmine 6.1 en un servidor Ubuntu, incluyendo:

- Instalación de Ruby mediante rbenv  
- Instalación de dependencias y bundler  
- Configuración de MariaDB  
- Migraciones de base de datos  
- Precompilación de assets  
- Integración con Apache mediante Passenger  
- Creación de un VirtualHost completo  

El objetivo es simular un despliegue profesional sin utilizar contenedores ni automatizaciones.

---

## 🚀 Tecnologías utilizadas
- Ubuntu Linux  
- Ruby 3.3.10  
- rbenv  
- Bundler  
- MariaDB  
- Redmine 6.1  
- Apache2  
- Passenger  
- Git  

---

## 🧩 Arquitectura del despliegue

El proyecto incluye:

- **Redmine** instalado en `/opt/redmine`  
- **MariaDB** como base de datos  
- Ruby **3.3.10** gestionado por rbenv  
- Apache como servidor web  
- Passenger para ejecutar la aplicación Ruby  
- VirtualHost dedicado  
- Assets precompilados  
- Migraciones completas  

---

## 📦 Instalación de dependencias

```bash
sudo apt update
sudo apt install -y git curl build-essential libssl-dev libreadline-dev zlib1g-dev \
                   libmysqlclient-dev libcurl4-openssl-dev apache2 \
                   libapache2-mod-passenger mariadb-server
```

---

## 🔧 Instalación de Ruby con rbenv

```bash
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init - bash)"' >> ~/.bashrc
source ~/.bashrc

git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
rbenv install 3.3.10
rbenv global 3.3.10
ruby -v
```

---

## 🐬 Configuración de MariaDB

```bash
sudo mysql -u root -p
```

En el intérprete de MariaDB:

```sql
CREATE DATABASE redmine CHARACTER SET utf8mb4;
CREATE USER 'redmine'@'localhost' IDENTIFIED BY 'redminepass';
GRANT ALL PRIVILEGES ON redmine.* TO 'redmine'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 📥 Descarga de Redmine

```bash
cd /opt
sudo git clone https://github.com/redmine/redmine.git --branch 6.1.0
sudo mv redmine redmine
sudo chown -R $USER:$USER redmine
cd redmine
```

---

## 📝 Configuración de database.yml

```bash
cp config/database.yml.example config/database.yml
nano config/database.yml
```

Contenido para producción:

```yaml
production:
  adapter: mysql2
  database: redmine
  host: localhost
  username: redmine
  password: "redminepass"
  encoding: utf8mb4
```

---

## 📦 Instalación de gemas y bundle

```bash
gem install bundler
bundle install --without development test
```

---

## 🗄️ Migraciones y datos iniciales

```bash
bundle exec rake generate_secret_token
RAILS_ENV=production bundle exec rake db:migrate
RAILS_ENV=production bundle exec rake redmine:load_default_data
```

Selecciona idioma **español** cuando lo pida.

---

## 🖼️ Precompilación de assets

```bash
RAILS_ENV=production bundle exec rake assets:precompile
```

---

## 🧩 Configuración de Apache + Passenger

Activar módulos:

```bash
sudo a2enmod passenger
sudo systemctl restart apache2
```

Crear VirtualHost:

```bash
sudo nano /etc/apache2/sites-available/redmine.conf
```

Contenido:

```apache
<VirtualHost *:80>
    ServerName redmine.local
    DocumentRoot /opt/redmine/public

    <Directory /opt/redmine/public>
        AllowOverride all
        Options -MultiViews
        Require all granted
    </Directory>

    PassengerRuby /home/TU_USUARIO/.rbenv/shims/ruby
</VirtualHost>
```

Activar el sitio:

```bash
sudo a2ensite redmine.conf
sudo systemctl reload apache2
```

---

## 🌐 Acceso desde el navegador

1. Editar `hosts` en Windows:  
   Ruta:  
   `C:\Windows\System32\drivers\etc\hosts`

2. Añadir línea:  
   ```
   192.168.X.X   redmine.local
   ```

3. Luego abrir:  
   🔗 **http://redmine.local**

---

## 📘 Qué aprendí

- Instalar Ruby desde cero con rbenv  
- Ejecutar aplicaciones Ruby on Rails con Passenger  
- Configurar MariaDB para producción  
- Migraciones y assets de Rails  
- Desplegar aplicaciones sin contenedores  
- Configurar Apache con VirtualHosts  
- Montar una aplicación web profesional completamente a mano  

