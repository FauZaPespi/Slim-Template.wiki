# Installation Guide

This comprehensive guide covers all methods of installing and configuring Slim-Template.

## System Requirements

### Minimum Requirements
- **PHP**: 8.2 or higher
- **Composer**: 2.0 or higher
- **Memory**: 512MB RAM minimum
- **Disk Space**: 100MB free space

### Recommended Requirements
- **PHP**: 8.3 (latest stable)
- **Composer**: Latest version
- **Memory**: 1GB+ RAM
- **Docker**: Latest stable version (if using Docker)
- **Docker Compose**: v2.0 or higher

### PHP Extensions Required
The following PHP extensions are required:
- `php-zip` - For package management
- `php-json` - For JSON handling
- `php-mbstring` - For string handling
- `php-curl` - For HTTP requests (if using external APIs)

## Installation Methods

### Method 1: Docker Installation (Recommended)

Docker provides a consistent, isolated environment for your application.

#### Step 1: Install Docker

**Windows & macOS:**
- Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop)

**Linux:**
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install docker.io docker-compose

# Fedora
sudo dnf install docker docker-compose

# Arch Linux
sudo pacman -S docker docker-compose
```

Start Docker service on Linux:
```bash
sudo systemctl start docker
sudo systemctl enable docker
```

#### Step 2: Clone the Repository

```bash
git clone https://github.com/FauZaPespi/Slim-Template.git my-project
cd my-project
```

#### Step 3: Configure Environment

Create a `.env` file (optional):
```bash
echo "APP_PORT=8000" > .env
```

Available environment variables:
- `APP_PORT` - The port your application will run on (default: 8000)

#### Step 4: Build and Start Containers

```bash
# Build and start containers in detached mode
docker-compose up -d
```

This command will:
- Build the PHP container from the Dockerfile
- Pull the Nginx Alpine image
- Create a bridge network for container communication
- Start both containers

#### Step 5: Install Dependencies

```bash
# Install Composer dependencies inside the container
docker-compose exec php composer install
```

#### Step 6: Verify Installation

Check if containers are running:
```bash
docker-compose ps
```

You should see:
```
NAME          STATUS    PORTS
slim_php      Up        9000/tcp
slim_nginx    Up        0.0.0.0:8000->80/tcp
```

Visit `http://localhost:8000` in your browser. You should see the welcome message.

### Method 2: Traditional PHP Installation

This method uses your local PHP installation without Docker.

#### Step 1: Install PHP

**Windows:**
- Download PHP from [windows.php.net](https://windows.php.net/download)
- Extract to `C:\php`
- Add `C:\php` to your system PATH

**macOS:**
```bash
# Using Homebrew
brew install php@8.2
```

**Linux:**
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install php8.2 php8.2-cli php8.2-zip php8.2-mbstring php8.2-curl

# Fedora
sudo dnf install php php-cli php-zip php-mbstring php-curl
```

#### Step 2: Install Composer

**Windows:**
- Download [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)
- Run the installer

**macOS & Linux:**
```bash
# Download installer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

# Install globally
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer

# Remove installer
php -r "unlink('composer-setup.php');"
```

Verify Composer installation:
```bash
composer --version
```

#### Step 3: Clone the Repository

```bash
git clone https://github.com/FauZaPespi/Slim-Template.git my-project
cd my-project
```

#### Step 4: Install Dependencies

```bash
composer install
```

This will download and install:
- `slim/slim` - The Slim Framework core
- `slim/psr7` - PSR-7 HTTP message implementation
- `slim/php-view` - PHP template renderer

#### Step 5: Start the Development Server

Using PHP's built-in web server:
```bash
php -S localhost:8000 -t public
```

The server will start on `http://localhost:8000`

#### Step 6: Verify Installation

Visit `http://localhost:8000` in your browser. You should see the welcome message.

### Method 3: Using an Existing Web Server

If you have Apache or Nginx already installed, you can use them instead.

#### Apache Configuration

1. **Enable mod_rewrite**:
```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

2. **Create VirtualHost** (`/etc/apache2/sites-available/slim-template.conf`):
```apache
<VirtualHost *:80>
    ServerName slim-template.local
    DocumentRoot /path/to/Slim-Template/public

    <Directory /path/to/Slim-Template/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/slim-template-error.log
    CustomLog ${APACHE_LOG_DIR}/slim-template-access.log combined
</VirtualHost>
```

3. **Create .htaccess** in `public/` directory:
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]
```

4. **Enable the site**:
```bash
sudo a2ensite slim-template
sudo systemctl reload apache2
```

5. **Add to hosts file** (`/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts`):
```
127.0.0.1 slim-template.local
```

#### Nginx Configuration

Create a server block (`/etc/nginx/sites-available/slim-template`):
```nginx
server {
    listen 80;
    server_name slim-template.local;
    root /path/to/Slim-Template/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

Enable the site:
```bash
sudo ln -s /etc/nginx/sites-available/slim-template /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## Post-Installation Configuration

### Setting Permissions

Ensure proper permissions on directories:

**Linux/macOS:**
```bash
# Make sure the web server can read files
chmod -R 755 .

# If you need to write to specific directories (like cache or logs)
chmod -R 775 storage  # if you add a storage directory
```

**Docker:**
Permissions are handled automatically by the container.

### Environment Configuration

While Slim-Template doesn't require a `.env` file by default, you may want to create one for custom configurations:

```bash
# Create .env file
touch .env
```

Example `.env` content:
```env
# Application Configuration
APP_PORT=8000
APP_ENV=development

# Database Configuration (if you add database support)
DB_HOST=localhost
DB_PORT=3306
DB_NAME=slim_app
DB_USER=root
DB_PASS=

# Session Configuration
SESSION_LIFETIME=7200
```

### Loading Environment Variables

To use `.env` files, install `vlucas/phpdotenv`:
```bash
composer require vlucas/phpdotenv
```

Then update `public/index.php`:
```php
<?php

require __DIR__ . '/../vendor/autoload.php';

// Load environment variables
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/..');
$dotenv->load();

use Slim\Factory\AppFactory;

$app = AppFactory::create();

require_once '../config/web-routes.php';

$app->run();
```

## Verifying Your Installation

### Check PHP Version
```bash
php -v
```

Should show PHP 8.2.0 or higher.

### Check Composer
```bash
composer diagnose
```

Should show no major issues.

### Check Dependencies
```bash
composer show
```

Should list:
- slim/slim
- slim/psr7
- slim/php-view

### Check Docker (if using Docker)
```bash
# Check container status
docker-compose ps

# Check container logs
docker-compose logs php
docker-compose logs nginx

# Access PHP container
docker-compose exec php bash
```

## Updating the Template

### Using Git

If you cloned from Git:
```bash
git pull origin main
composer install
```

### Using Composer

Update dependencies:
```bash
composer update
```

### With Docker

Rebuild containers after updates:
```bash
docker-compose down
docker-compose up -d --build
docker-compose exec php composer install
```

## Uninstallation

### Docker Installation

```bash
# Stop and remove containers
docker-compose down

# Remove volumes (optional)
docker-compose down -v

# Remove images (optional)
docker rmi slim-template_php nginx:alpine
```

### Traditional Installation

```bash
# Just delete the project directory
rm -rf my-project
```

If using Apache/Nginx:
```bash
# Disable the site
sudo a2dissite slim-template  # Apache
sudo rm /etc/nginx/sites-enabled/slim-template  # Nginx

# Reload web server
sudo systemctl reload apache2  # Apache
sudo systemctl reload nginx    # Nginx
```

## Common Installation Issues

### Port Already in Use

**Error**: `Bind for 0.0.0.0:8000 failed: port is already allocated`

**Solution**: Change the port in `.env` or use a different port:
```bash
APP_PORT=8080 docker-compose up -d
```

### Composer Install Fails

**Error**: `Your requirements could not be resolved to an installable set of packages`

**Solution**: Update Composer and try again:
```bash
composer self-update
composer install
```

### Permission Denied Errors

**Linux/macOS Solution**:
```bash
sudo chown -R $USER:$USER .
chmod -R 755 .
```

**Docker Solution**:
```bash
docker-compose exec php chown -R www-data:www-data /var/www/html
```

### PHP Version Too Old

**Error**: `requires php ^8.2 but your php version does not satisfy that requirement`

**Solution**: Upgrade PHP or use Docker (which includes PHP 8.2).

## Next Steps

After successful installation:
1. Read the [Project Structure](Project-Structure.md) guide
2. Learn about [Controllers](Controllers.md)
3. Explore [Routing](Routing.md)
4. Set up [Database Integration](Database-Integration.md)
