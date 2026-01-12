# Docker Deployment

Complete guide to deploying and managing Slim-Template with Docker.

## Docker Architecture

Slim-Template uses a two-container architecture:

- **PHP Container** - Runs PHP-FPM 8.2 with Composer
- **Nginx Container** - Serves as the web server and reverse proxy

### Container Communication

Containers communicate through a bridge network named `app_network`, allowing the Nginx container to forward PHP requests to the PHP-FPM container.

## Docker Configuration Files

### Dockerfile

The Dockerfile defines the PHP container:

```dockerfile
FROM php:8.2-fpm

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev \
    && docker-php-ext-install zip

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

**Components**:
- **Base Image**: `php:8.2-fpm` - PHP 8.2 with FastCGI Process Manager
- **System Tools**: git, unzip (required for Composer)
- **PHP Extensions**: zip (for package management)
- **Composer**: Latest version copied from official image

### docker-compose.yml

Orchestrates all services:

```yaml
services:
  php:
    container_name: slim_php
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - .:/var/www/html
    networks:
      - app_network

  nginx:
    image: nginx:alpine
    container_name: slim_nginx
    ports:
      - "${APP_PORT:-8000}:80"
    volumes:
      - .:/var/www/html
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
    networks:
      - app_network

networks:
  app_network:
    driver: bridge
```

### Nginx Configuration

Create `docker/nginx.conf` if it doesn't exist:

```nginx
server {
    listen 80;
    server_name localhost;
    root /var/www/html/public;
    index index.php index.html;

    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    # Main location block
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP-FPM configuration
    location ~ \.php$ {
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # Deny access to hidden files
    location ~ /\. {
        deny all;
    }

    # Deny access to sensitive files
    location ~ /(vendor|config|src)/.*\.php$ {
        deny all;
    }
}
```

## Basic Docker Commands

### Starting Containers

```bash
# Start containers in detached mode
docker-compose up -d

# Start with rebuild
docker-compose up -d --build

# View startup logs
docker-compose up
```

### Stopping Containers

```bash
# Stop containers
docker-compose stop

# Stop and remove containers
docker-compose down

# Stop, remove containers, and delete volumes
docker-compose down -v
```

### Viewing Logs

```bash
# View all logs
docker-compose logs

# Follow logs in real-time
docker-compose logs -f

# View logs for specific service
docker-compose logs php
docker-compose logs nginx

# View last 100 lines
docker-compose logs --tail=100 -f
```

### Container Status

```bash
# List running containers
docker-compose ps

# View resource usage
docker stats

# Inspect container
docker inspect slim_php
```

### Accessing Containers

```bash
# Access PHP container shell
docker-compose exec php bash

# Access as root
docker-compose exec -u root php bash

# Run single command
docker-compose exec php php -v
docker-compose exec php composer --version
```

## Managing Dependencies

### Installing Packages

```bash
# Install Composer packages
docker-compose exec php composer install

# Add new package
docker-compose exec php composer require vendor/package

# Update packages
docker-compose exec php composer update

# Remove package
docker-compose exec php composer remove vendor/package
```

### Running PHP Commands

```bash
# Check PHP version
docker-compose exec php php -v

# Run PHP script
docker-compose exec php php script.php

# Check loaded extensions
docker-compose exec php php -m
```

## Development Workflow

### Hot Reloading

Changes to PHP files are reflected immediately due to volume mounting:

```yaml
volumes:
  - .:/var/www/html  # Project files synced in real-time
```

Simply edit your files and refresh the browser—no container restart needed.

### Installing PHP Extensions

Edit your `Dockerfile`:

```dockerfile
FROM php:8.2-fpm

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev

# Install PHP extensions
RUN docker-php-ext-install zip pdo pdo_mysql
RUN docker-php-ext-configure gd --with-freetype --with-jpeg
RUN docker-php-ext-install gd

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

Rebuild the container:

```bash
docker-compose down
docker-compose up -d --build
```

### Adding a Database

Add MySQL to `docker-compose.yml`:

```yaml
services:
  php:
    container_name: slim_php
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - .:/var/www/html
    depends_on:
      - mysql
    networks:
      - app_network

  nginx:
    image: nginx:alpine
    container_name: slim_nginx
    ports:
      - "${APP_PORT:-8000}:80"
    volumes:
      - .:/var/www/html
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
    networks:
      - app_network

  mysql:
    image: mysql:8.0
    container_name: slim_mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASS:-secret}
      MYSQL_DATABASE: ${DB_NAME:-slim_app}
      MYSQL_USER: ${DB_USER:-slim_user}
      MYSQL_PASSWORD: ${DB_PASS:-secret}
    ports:
      - "${DB_PORT:-3306}:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - app_network

networks:
  app_network:
    driver: bridge

volumes:
  mysql_data:
    driver: local
```

Update `.env`:

```env
DB_HOST=mysql
DB_PORT=3306
DB_NAME=slim_app
DB_USER=slim_user
DB_PASS=secret
DB_ROOT_PASS=secret
```

Start services:

```bash
docker-compose down
docker-compose up -d
```

### Adding Redis

Add Redis to `docker-compose.yml`:

```yaml
  redis:
    image: redis:alpine
    container_name: slim_redis
    ports:
      - "6379:6379"
    networks:
      - app_network
```

Install PHP Redis extension:

```dockerfile
# In Dockerfile
RUN pecl install redis && docker-php-ext-enable redis
```

## Production Deployment

### Optimizing for Production

#### 1. Create Production Dockerfile

Create `Dockerfile.prod`:

```dockerfile
FROM php:8.2-fpm

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev \
    && docker-php-ext-install zip opcache pdo pdo_mysql

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /var/www/html

# Copy project files
COPY . /var/www/html

# Install dependencies (production only)
RUN composer install --no-dev --optimize-autoloader --no-interaction

# Set permissions
RUN chown -R www-data:www-data /var/www/html

# PHP production configuration
COPY docker/php.prod.ini /usr/local/etc/php/conf.d/custom.ini
```

#### 2. PHP Production Configuration

Create `docker/php.prod.ini`:

```ini
; Performance
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.revalidate_freq=2
opcache.fast_shutdown=1

; Security
expose_php=Off
display_errors=Off
log_errors=On
error_log=/var/log/php_errors.log

; Resource limits
memory_limit=256M
max_execution_time=30
upload_max_filesize=10M
post_max_size=10M
```

#### 3. Production docker-compose

Create `docker-compose.prod.yml`:

```yaml
services:
  php:
    build:
      context: .
      dockerfile: Dockerfile.prod
    container_name: slim_php_prod
    restart: always
    environment:
      - APP_ENV=production
    networks:
      - app_network

  nginx:
    image: nginx:alpine
    container_name: slim_nginx_prod
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./docker/nginx.prod.conf:/etc/nginx/conf.d/default.conf
      - ./docker/ssl:/etc/nginx/ssl
    depends_on:
      - php
    networks:
      - app_network

networks:
  app_network:
    driver: bridge
```

#### 4. Production Nginx Configuration

Create `docker/nginx.prod.conf`:

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    root /var/www/html/public;
    index index.php;

    # SSL Configuration
    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;

        # Security
        fastcgi_hide_header X-Powered-By;
    }

    location ~ /\. {
        deny all;
    }

    # Cache static files
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

### Deploying to Production

1. **Prepare environment**:
```bash
cp .env.example .env
# Edit .env with production values
```

2. **Build and start**:
```bash
docker-compose -f docker-compose.prod.yml up -d --build
```

3. **Verify deployment**:
```bash
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs -f
```

## Docker Best Practices

### 1. Use Multi-Stage Builds

Reduce image size:

```dockerfile
# Build stage
FROM php:8.2-fpm AS builder

WORKDIR /var/www/html
COPY . .

RUN composer install --no-dev --optimize-autoloader

# Production stage
FROM php:8.2-fpm

COPY --from=builder /var/www/html /var/www/html

WORKDIR /var/www/html
```

### 2. Layer Caching

Order Dockerfile commands for optimal caching:

```dockerfile
FROM php:8.2-fpm

# Install system dependencies (changes rarely)
RUN apt-get update && apt-get install -y git unzip libzip-dev

# Install PHP extensions (changes rarely)
RUN docker-php-ext-install zip

# Install Composer (changes rarely)
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Copy composer files first (changes occasionally)
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts

# Copy application files (changes frequently)
COPY . .

# Run final composer scripts
RUN composer dump-autoload --optimize
```

### 3. Use .dockerignore

Create `.dockerignore`:

```
.git
.env
.env.*
vendor
node_modules
tests
*.md
.gitignore
docker-compose.yml
Dockerfile
```

### 4. Health Checks

Add health checks to `docker-compose.yml`:

```yaml
  php:
    build: .
    healthcheck:
      test: ["CMD-SHELL", "php -v || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### 5. Resource Limits

Prevent resource exhaustion:

```yaml
  php:
    build: .
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          memory: 256M
```

## Troubleshooting

### Container Won't Start

```bash
# Check logs
docker-compose logs php

# Rebuild container
docker-compose down
docker-compose up -d --build

# Remove all containers and rebuild
docker-compose down -v
docker system prune -a
docker-compose up -d --build
```

### Permission Issues

```bash
# Fix permissions in PHP container
docker-compose exec -u root php chown -R www-data:www-data /var/www/html

# Or from host (Linux/Mac)
sudo chown -R $USER:$USER .
```

### Port Already in Use

```bash
# Change port in .env
echo "APP_PORT=8080" >> .env

# Or stop conflicting service
sudo lsof -i :8000
sudo kill -9 <PID>
```

### Database Connection Fails

1. Check if MySQL container is running:
```bash
docker-compose ps
```

2. Verify connection from PHP container:
```bash
docker-compose exec php ping mysql
```

3. Check database credentials in `.env`

4. Restart containers:
```bash
docker-compose restart
```

## Monitoring and Logging

### View Application Logs

```bash
# All logs
docker-compose logs -f

# PHP errors
docker-compose exec php tail -f /var/log/php_errors.log

# Nginx access logs
docker-compose exec nginx tail -f /var/log/nginx/access.log

# Nginx error logs
docker-compose exec nginx tail -f /var/log/nginx/error.log
```

### Container Statistics

```bash
# Real-time stats
docker stats

# Specific container
docker stats slim_php slim_nginx
```

## Backup and Restore

### Backup Database

```bash
# Create backup
docker-compose exec mysql mysqldump -u root -p slim_app > backup.sql

# Or with environment variables
docker-compose exec mysql mysqldump -u $DB_USER -p$DB_PASS $DB_NAME > backup.sql
```

### Restore Database

```bash
# Restore from backup
docker-compose exec -T mysql mysql -u root -p slim_app < backup.sql
```

### Backup Volumes

```bash
# Backup volume
docker run --rm -v slim_mysql_data:/data -v $(pwd):/backup alpine tar czf /backup/mysql_backup.tar.gz -C /data .

# Restore volume
docker run --rm -v slim_mysql_data:/data -v $(pwd):/backup alpine tar xzf /backup/mysql_backup.tar.gz -C /data
```

## Next Steps

- Review [Best Practices & Security](Best-Practices.md)
- Check [FAQ & Troubleshooting](FAQ-and-Troubleshooting.md)
- Learn about [Configuration](Configuration.md)
