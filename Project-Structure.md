# Project Structure

Understanding the project structure is essential for working effectively with Slim-Template. This guide explains the purpose of each directory and file.

## Directory Overview

```
Slim-Template/
├── config/                 # Configuration files
│   └── web-routes.php      # Route definitions
├── docker/                 # Docker-specific configurations
├── public/                 # Publicly accessible files
│   └── index.php           # Application entry point
├── src/                    # Application source code
│   └── Controllers/        # Controller classes
│       └── MainController.php
├── view/                   # View template files
│   ├── layout.php          # Master layout template
│   └── home.php            # Homepage template
├── vendor/                 # Composer dependencies (auto-generated)
├── .env                    # Environment variables (create manually)
├── composer.json           # PHP dependency definitions
├── composer.lock           # Locked dependency versions
├── docker-compose.yml      # Docker Compose configuration
├── Dockerfile              # PHP container definition
└── README.md               # Project documentation
```

## Core Directories

### `/config` - Configuration Files

This directory contains all configuration files for your application.

**`web-routes.php`**
- Defines all HTTP routes for your application
- Maps URLs to controller methods
- Handles session initialization
- Example structure:
```php
<?php

use Fauza\Template\Controllers\MainController;

session_start();

$app->get('/', [ MainController::class, 'home' ]);
$app->get('/api', [ MainController::class, 'api' ]);
```

**Best Practices**:
- Keep routes organized and grouped by feature
- Use descriptive route names
- Comment complex route patterns
- Consider separating API and web routes for larger applications

**Extending Configuration**:
You can add additional configuration files here:
- `database.php` - Database connection settings
- `middleware.php` - Application middleware
- `settings.php` - Application-wide settings

### `/docker` - Docker Configuration

Contains Docker-specific configuration files.

**Expected Contents**:
- `nginx.conf` - Nginx server configuration
- Custom Docker configurations

**Purpose**:
- Configure web server behavior
- Set up SSL/TLS certificates
- Define server blocks for routing
- Optimize performance settings

### `/public` - Web Root Directory

This is the only directory accessible from the web. All HTTP requests are routed through this directory.

**`index.php`** - Application Entry Point
```php
<?php

require __DIR__ . '/../vendor/autoload.php';

use Slim\Factory\AppFactory;

$app = AppFactory::create();

require_once '../config/web-routes.php';

$app->run();
```

**Flow**:
1. Loads Composer autoloader
2. Creates Slim application instance
3. Loads route definitions
4. Starts the application to handle requests

**Security Benefits**:
- Source code stays outside web root
- Prevents direct access to sensitive files
- Reduces attack surface

**Adding Static Assets**:
Place public assets here:
```
public/
├── index.php
├── css/
│   └── style.css
├── js/
│   └── app.js
└── images/
    └── logo.png
```

Access in views:
```html
<link rel="stylesheet" href="/css/style.css">
<script src="/js/app.js"></script>
<img src="/images/logo.png" alt="Logo">
```

### `/src` - Application Source Code

Contains all PHP application code organized by responsibility.

**Current Structure**:
```
src/
└── Controllers/
    └── MainController.php
```

**Recommended Expansion**:
```
src/
├── Controllers/        # Request handlers
│   ├── MainController.php
│   ├── UserController.php
│   └── ApiController.php
├── Models/            # Data models
│   ├── User.php
│   └── Product.php
├── Middleware/        # Custom middleware
│   ├── AuthMiddleware.php
│   └── ValidationMiddleware.php
├── Services/          # Business logic
│   ├── UserService.php
│   └── EmailService.php
└── Helpers/           # Utility functions
    └── functions.php
```

**Namespace Structure**:
All classes follow PSR-4 autoloading:
- Base namespace: `Fauza\Template`
- Controllers: `Fauza\Template\Controllers`
- Models: `Fauza\Template\Models`
- Middleware: `Fauza\Template\Middleware`

Example class:
```php
<?php

namespace Fauza\Template\Controllers;

class UserController
{
    // Controller code
}
```

### `/view` - Template Files

Contains all view templates for rendering HTML.

**Current Templates**:

**`layout.php`** - Master Layout
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= $title ?></title>
</head>
<body>
    <main>
        <?= $content ?>
    </main>
    <footer>
        <p>&copy; <?= date("Y") ?> - Created with Slim Framework</p>
    </footer>
</body>
</html>
```

**`home.php`** - Homepage Content
```php
<p>Hello World! Slim fonctionne avec Docker.</p>
```

**Template Organization**:
For larger applications, organize views by feature:
```
view/
├── layout.php              # Master layout
├── layouts/                # Alternative layouts
│   ├── admin.php
│   └── minimal.php
├── home.php
├── user/                   # User-related views
│   ├── profile.php
│   ├── edit.php
│   └── list.php
├── partials/               # Reusable components
│   ├── header.php
│   ├── nav.php
│   └── footer.php
└── errors/                 # Error pages
    ├── 404.php
    └── 500.php
```

### `/vendor` - Composer Dependencies

Auto-generated directory containing all PHP packages installed via Composer.

**Important**:
- Never modify files in this directory
- Add `/vendor` to `.gitignore`
- Generated by `composer install`
- Contents defined in `composer.json`

**Contents**:
- `slim/slim` - Slim Framework core
- `slim/psr7` - PSR-7 HTTP messages
- `slim/php-view` - PHP templating engine
- `autoload.php` - PSR-4 autoloader

## Configuration Files

### `composer.json` - PHP Dependencies

Defines project dependencies and autoloading rules.

```json
{
    "name": "fauza/template",
    "description": "Best template of all time !!!",
    "type": "project",
    "license": "Palms",
    "authors": [
        {
            "name": "FauZaPespi"
        }
    ],
    "minimum-stability": "stable",
    "require": {
        "slim/slim": "^4.15",
        "slim/psr7": "^1.8",
        "slim/php-view": "^3.4"
    },
    "autoload": {
        "psr-4": {
            "Fauza\\Template\\": "src/"
        }
    }
}
```

**Key Sections**:
- `require` - Production dependencies
- `autoload` - PSR-4 namespace mapping
- `require-dev` - Development dependencies (add as needed)

**Adding Dependencies**:
```bash
composer require vendor/package
```

### `docker-compose.yml` - Docker Services

Defines Docker services and their configuration.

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

**Services**:
- `php` - PHP-FPM 8.2 container
- `nginx` - Nginx web server

**Networks**:
- `app_network` - Bridge network connecting services

### `Dockerfile` - PHP Container

Defines the PHP container image.

```dockerfile
FROM php:8.2-fpm

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev

# Install PHP extensions
RUN docker-php-ext-install zip

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

**Components**:
- Base image: PHP 8.2 with FPM
- System tools: git, unzip
- PHP extensions: zip
- Composer: Latest version

## File Naming Conventions

### Controllers
- PascalCase: `UserController.php`
- Suffix with `Controller`
- One controller per file

### Views
- lowercase with hyphens: `user-profile.php`
- Or lowercase: `profile.php`
- Use `.php` extension

### Configuration
- lowercase with hyphens: `web-routes.php`
- Descriptive names: `database.php`, `middleware.php`

## Adding New Components

### Adding a Model Class

1. Create `src/Models/User.php`:
```php
<?php

namespace Fauza\Template\Models;

class User
{
    private int $id;
    private string $name;
    private string $email;

    public function __construct(int $id, string $name, string $email)
    {
        $this->id = $id;
        $this->name = $name;
        $this->email = $email;
    }

    public function getName(): string
    {
        return $this->name;
    }

    // Add more methods...
}
```

2. No configuration needed - PSR-4 autoloading handles it automatically!

### Adding Middleware

1. Create `src/Middleware/AuthMiddleware.php`:
```php
<?php

namespace Fauza\Template\Middleware;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Psr\Http\Server\RequestHandlerInterface as RequestHandler;

class AuthMiddleware
{
    public function __invoke(Request $request, RequestHandler $handler): Response
    {
        // Authentication logic here
        $response = $handler->handle($request);
        return $response;
    }
}
```

2. Register in routes:
```php
use Fauza\Template\Middleware\AuthMiddleware;

$app->get('/admin', [AdminController::class, 'index'])
    ->add(new AuthMiddleware());
```

## Best Practices

### Directory Organization
- Keep related files together
- Use subdirectories for feature grouping
- Maintain consistent naming conventions
- Separate concerns (MVC pattern)

### Security
- Keep sensitive files outside `/public`
- Never commit `.env` files
- Use `.gitignore` for sensitive data
- Validate all user input

### Maintainability
- One class per file
- Descriptive file names
- Logical directory structure
- Comment complex configurations

## Next Steps

- Learn about [Controllers](Controllers.md)
- Understand [Views & Templates](Views-and-Templates.md)
- Explore [Routing](Routing.md)
- Set up [Database Integration](Database-Integration.md)
