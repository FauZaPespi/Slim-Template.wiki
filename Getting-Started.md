# Getting Started

This guide will help you create your first application with Slim-Template in just a few minutes.

## Prerequisites

Before you begin, make sure you have one of the following setups:

### Option 1: Docker Setup (Recommended)
- Docker Desktop or Docker Engine
- Docker Compose

### Option 2: Traditional PHP Setup
- PHP 8.2 or higher
- Composer
- A web server (Apache, Nginx, or use PHP's built-in server)

## Installation

### Using Docker (Recommended)

1. **Clone the repository**
```bash
git clone https://github.com/FauZaPespi/Slim-Template.git my-project
cd my-project
```

2. **Start the Docker containers**
```bash
docker-compose up -d
```

3. **Install Composer dependencies**
```bash
docker-compose exec php composer install
```

4. **Access your application**

Open your browser and navigate to:
```
http://localhost:8000
```

You should see "Hello World! Slim fonctionne avec Docker."

### Without Docker

1. **Clone the repository**
```bash
git clone https://github.com/FauZaPespi/Slim-Template.git my-project
cd my-project
```

2. **Install Composer dependencies**
```bash
composer install
```

3. **Start the PHP built-in server**
```bash
php -S localhost:8000 -t public
```

4. **Access your application**

Open your browser and navigate to:
```
http://localhost:8000
```

## Your First Route

Let's create a simple "About" page to understand how Slim-Template works.

### Step 1: Create a Controller

Create a new file `src/Controllers/AboutController.php`:

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Slim\Views\PhpRenderer;

class AboutController
{
    public function index(Request $req, Response $resp, array $args): Response
    {
        $renderer = new PhpRenderer("../view");
        $renderer->setLayout("layout.php");

        return $renderer->render($resp, "about.php", [
            "title" => "About Us",
            "heading" => "About Our Application"
        ]);
    }
}
```

### Step 2: Create a View

Create a new file `view/about.php`:

```php
<div class="about-page">
    <h1><?= htmlspecialchars($heading) ?></h1>
    <p>This is a simple about page created with Slim-Template.</p>
    <p>It demonstrates how easy it is to create new pages!</p>
</div>
```

### Step 3: Add a Route

Open `config/web-routes.php` and add your new route:

```php
<?php

use Fauza\Template\Controllers\MainController;
use Fauza\Template\Controllers\AboutController;

session_start();

$app->get('/', [ MainController::class, 'home' ]);
$app->get('/api', [ MainController::class, 'api' ]);

// Add your new route here
$app->get('/about', [ AboutController::class, 'index' ]);
```

### Step 4: Test Your New Page

Visit `http://localhost:8000/about` in your browser. You should see your new about page!

## Understanding the Request Flow

Let's trace how a request flows through your application:

1. **Entry Point** (`public/index.php`)
   - All requests go through this file
   - Loads Composer autoloader
   - Creates Slim application instance
   - Loads route configuration
   - Runs the application

2. **Routing** (`config/web-routes.php`)
   - Matches the URL path to a controller method
   - Extracts route parameters if any

3. **Controller** (`src/Controllers/`)
   - Receives the request
   - Processes business logic
   - Prepares data for the view
   - Returns a response

4. **View** (`view/`)
   - Receives data from controller
   - Renders HTML using PHP templates
   - Applies master layout if configured

5. **Response**
   - HTML is sent back to the browser

## Project Structure Overview

Here's what each directory contains:

```
Slim-Template/
├── config/              # Configuration files
│   └── web-routes.php   # Route definitions
├── docker/              # Docker-specific files
├── public/              # Web-accessible files
│   └── index.php        # Application entry point
├── src/                 # Application source code
│   └── Controllers/     # Controller classes
├── view/                # Template files
│   ├── layout.php       # Master layout
│   └── home.php         # Page templates
├── vendor/              # Composer dependencies (auto-generated)
├── composer.json        # PHP dependencies
├── docker-compose.yml   # Docker services configuration
└── Dockerfile           # PHP container configuration
```

## Common Tasks

### Adding a New Page
1. Create a controller in `src/Controllers/`
2. Create a view in `view/`
3. Add a route in `config/web-routes.php`

### Creating an API Endpoint
```php
public function apiData(Request $req, Response $resp, array $args): Response
{
    $data = [
        'status' => 'success',
        'message' => 'API is working'
    ];

    $resp->getBody()->write(json_encode($data));
    return $resp->withHeader('Content-Type', 'application/json');
}
```

### Accessing Request Parameters
```php
// GET parameters
$queryParams = $req->getQueryParams();
$name = $queryParams['name'] ?? 'Guest';

// POST data
$postData = $req->getParsedBody();
$email = $postData['email'] ?? '';

// Route parameters
$userId = $args['id'] ?? null;
```

## Next Steps

Now that you have a basic understanding, explore these topics:

- **[Installation Guide](Installation.md)** - Detailed installation and configuration
- **[Project Structure](Project-Structure.md)** - In-depth look at the project organization
- **[Controllers](Controllers.md)** - Learn more about creating controllers
- **[Views & Templates](Views-and-Templates.md)** - Master the templating system
- **[Routing](Routing.md)** - Advanced routing techniques
- **[Database Integration](Database-Integration.md)** - Connect to databases

## Troubleshooting

### Port Already in Use

If port 8000 is already in use, change it in your `.env` file:

```env
APP_PORT=8080
```

Or when using PHP's built-in server:
```bash
php -S localhost:8080 -t public
```

### Docker Container Issues

If containers won't start:
```bash
docker-compose down
docker-compose up -d --build
```

### Composer Dependencies Not Loading

Make sure you've run:
```bash
composer install
```

Or with Docker:
```bash
docker-compose exec php composer install
```

### Changes Not Showing

- Clear your browser cache
- Check if you're editing the correct file
- Restart the PHP server or Docker containers

## Getting Help

- Check the [FAQ & Troubleshooting](FAQ-and-Troubleshooting.md) page
- Review the [Slim Framework Documentation](https://www.slimframework.com/)
- Open an issue on [GitHub](https://github.com/FauZaPespi/Slim-Template/issues)
