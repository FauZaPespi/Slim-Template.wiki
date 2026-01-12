# Configuration

Learn how to configure Slim-Template for different environments and use cases.

## Environment Configuration

### Creating a .env File

Environment variables allow you to configure your application without changing code.

Create a `.env` file in your project root:

```env
# Application
APP_ENV=development
APP_PORT=8000
APP_DEBUG=true
APP_URL=http://localhost:8000

# Database (if using)
DB_HOST=localhost
DB_PORT=3306
DB_NAME=slim_app
DB_USER=root
DB_PASS=secret

# Session
SESSION_LIFETIME=7200
SESSION_NAME=slim_session

# Security
APP_KEY=your-secret-key-here
```

### Loading Environment Variables

Install the dotenv package:

```bash
composer require vlucas/phpdotenv
```

Update `public/index.php`:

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

### Accessing Environment Variables

In your code:

```php
// Using $_ENV
$appEnv = $_ENV['APP_ENV'] ?? 'production';
$dbHost = $_ENV['DB_HOST'] ?? 'localhost';

// Using getenv()
$appEnv = getenv('APP_ENV') ?: 'production';

// With default values
$debug = $_ENV['APP_DEBUG'] ?? false;
```

### Environment-Specific Files

Create different `.env` files for different environments:

- `.env` - Default configuration
- `.env.local` - Local development overrides
- `.env.production` - Production settings
- `.env.testing` - Testing configuration

Load specific environment:

```php
$envFile = $_ENV['APP_ENV'] === 'production' ? '.env.production' : '.env';
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/..', $envFile);
$dotenv->load();
```

### Security Best Practices

1. **Never commit `.env` files** to version control

Add to `.gitignore`:
```
.env
.env.local
.env.production
```

2. **Commit `.env.example`** as a template

Create `.env.example`:
```env
# Application
APP_ENV=development
APP_PORT=8000
APP_DEBUG=true
APP_URL=http://localhost:8000

# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=
DB_USER=
DB_PASS=

# Session
SESSION_LIFETIME=7200
SESSION_NAME=slim_session
```

3. **Use strong secret keys**

Generate secure keys:
```php
echo bin2hex(random_bytes(32));
```

## Application Settings

### Creating a Settings File

Create `config/settings.php`:

```php
<?php

return [
    'app' => [
        'name' => $_ENV['APP_NAME'] ?? 'Slim Template',
        'env' => $_ENV['APP_ENV'] ?? 'production',
        'debug' => $_ENV['APP_DEBUG'] ?? false,
        'url' => $_ENV['APP_URL'] ?? 'http://localhost',
    ],

    'session' => [
        'name' => $_ENV['SESSION_NAME'] ?? 'slim_session',
        'lifetime' => $_ENV['SESSION_LIFETIME'] ?? 7200,
        'secure' => $_ENV['APP_ENV'] === 'production',
        'httponly' => true,
        'samesite' => 'Lax',
    ],

    'view' => [
        'path' => __DIR__ . '/../view',
        'cache' => $_ENV['APP_ENV'] === 'production'
            ? __DIR__ . '/../cache/views'
            : false,
    ],

    'database' => [
        'driver' => $_ENV['DB_DRIVER'] ?? 'mysql',
        'host' => $_ENV['DB_HOST'] ?? 'localhost',
        'port' => $_ENV['DB_PORT'] ?? 3306,
        'database' => $_ENV['DB_NAME'] ?? '',
        'username' => $_ENV['DB_USER'] ?? '',
        'password' => $_ENV['DB_PASS'] ?? '',
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
    ],

    'logging' => [
        'name' => 'slim-app',
        'path' => __DIR__ . '/../logs/app.log',
        'level' => $_ENV['LOG_LEVEL'] ?? 'info',
    ],
];
```

### Loading Settings

Load settings in `public/index.php`:

```php
<?php

require __DIR__ . '/../vendor/autoload.php';

// Load environment
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/..');
$dotenv->load();

// Load settings
$settings = require __DIR__ . '/../config/settings.php';

use Slim\Factory\AppFactory;

$app = AppFactory::create();

// Store settings in app container (optional)
$container = $app->getContainer();
$container->set('settings', $settings);

require_once '../config/web-routes.php';

$app->run();
```

### Accessing Settings

From a controller:

```php
public function index(Request $req, Response $resp, array $args): Response
{
    $settings = require __DIR__ . '/../../config/settings.php';

    $appName = $settings['app']['name'];
    $isDebug = $settings['app']['debug'];

    // Use settings...
}
```

With dependency injection:

```php
class UserController
{
    private array $settings;

    public function __construct(array $settings)
    {
        $this->settings = $settings;
    }

    public function index(Request $req, Response $resp, array $args): Response
    {
        $appName = $this->settings['app']['name'];
        // Use settings...
    }
}
```

## Session Configuration

### Basic Session Setup

In `config/web-routes.php`:

```php
<?php

// Start session with default settings
session_start();

// Routes...
```

### Advanced Session Configuration

Create `config/session.php`:

```php
<?php

// Load settings
$settings = require __DIR__ . '/settings.php';
$sessionConfig = $settings['session'];

// Configure session
ini_set('session.name', $sessionConfig['name']);
ini_set('session.gc_maxlifetime', $sessionConfig['lifetime']);
ini_set('session.cookie_lifetime', $sessionConfig['lifetime']);
ini_set('session.cookie_httponly', $sessionConfig['httponly']);
ini_set('session.cookie_secure', $sessionConfig['secure']);
ini_set('session.cookie_samesite', $sessionConfig['samesite']);

// Start session
session_start();
```

Load in `config/web-routes.php`:

```php
<?php

require_once __DIR__ . '/session.php';

// Routes...
```

### Session Usage

```php
// Set session data
$_SESSION['user_id'] = 123;
$_SESSION['username'] = 'john_doe';

// Get session data
$userId = $_SESSION['user_id'] ?? null;

// Check if session exists
if (isset($_SESSION['user_id'])) {
    // User is logged in
}

// Remove session data
unset($_SESSION['user_id']);

// Destroy session
session_destroy();
```

### Flash Messages

Implement flash messages for one-time notifications:

```php
// Helper function (add to src/Helpers/functions.php)
function flash(string $key, $value = null)
{
    if ($value === null) {
        // Get and remove flash message
        $message = $_SESSION["flash_{$key}"] ?? null;
        unset($_SESSION["flash_{$key}"]);
        return $message;
    }

    // Set flash message
    $_SESSION["flash_{$key}"] = $value;
}

// Set flash message
flash('success', 'User created successfully!');

// Redirect
return $resp->withHeader('Location', '/users')->withStatus(302);

// In next request, get flash message
$successMessage = flash('success');
```

In views:

```php
<?php if ($success = flash('success')): ?>
    <div class="alert alert-success">
        <?= htmlspecialchars($success) ?>
    </div>
<?php endif; ?>

<?php if ($error = flash('error')): ?>
    <div class="alert alert-error">
        <?= htmlspecialchars($error) ?>
    </div>
<?php endif; ?>
```

## Error Handling Configuration

### Development Mode

Enable detailed error messages in development:

```php
use Slim\Factory\AppFactory;

$app = AppFactory::create();

// Enable error details in development
$displayErrorDetails = $_ENV['APP_ENV'] !== 'production';
$logErrors = true;
$logErrorDetails = true;

$errorMiddleware = $app->addErrorMiddleware(
    $displayErrorDetails,
    $logErrors,
    $logErrorDetails
);
```

### Custom Error Handler

Create a custom error handler:

```php
$errorMiddleware = $app->addErrorMiddleware(true, true, true);

$errorHandler = $errorMiddleware->getDefaultErrorHandler();
$errorHandler->forceContentType('text/html');

// Register custom renderer
$errorHandler->registerErrorRenderer('text/html', function () use ($app) {
    return new class {
        public function __invoke($exception, bool $displayErrorDetails) {
            $renderer = new \Slim\Views\PhpRenderer("../view");

            $status = 500;
            if (method_exists($exception, 'getStatusCode')) {
                $status = $exception->getStatusCode();
            }

            $response = new \Slim\Psr7\Response();

            return $renderer->render($response->withStatus($status), "errors/{$status}.php", [
                'title' => "Error {$status}",
                'message' => $displayErrorDetails ? $exception->getMessage() : 'An error occurred'
            ]);
        }
    };
});
```

Create error views:

**view/errors/404.php**:
```php
<h1>404 - Page Not Found</h1>
<p><?= htmlspecialchars($message ?? 'The page you are looking for does not exist.') ?></p>
```

**view/errors/500.php**:
```php
<h1>500 - Server Error</h1>
<p><?= htmlspecialchars($message ?? 'An internal server error occurred.') ?></p>
```

## Logging Configuration

### Installing Monolog

```bash
composer require monolog/monolog
```

### Basic Logging Setup

Create `config/logging.php`:

```php
<?php

use Monolog\Logger;
use Monolog\Handler\StreamHandler;

$settings = require __DIR__ . '/settings.php';
$logConfig = $settings['logging'];

$logger = new Logger($logConfig['name']);
$logger->pushHandler(new StreamHandler(
    $logConfig['path'],
    Logger::DEBUG
));

return $logger;
```

### Using the Logger

```php
$logger = require __DIR__ . '/../../config/logging.php';

$logger->info('User logged in', ['user_id' => 123]);
$logger->warning('Invalid login attempt', ['ip' => $_SERVER['REMOTE_ADDR']]);
$logger->error('Database connection failed', ['error' => $exception->getMessage()]);
```

### Request Logging Middleware

Create middleware to log all requests:

```php
<?php

namespace Fauza\Template\Middleware;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Psr\Http\Server\RequestHandlerInterface as RequestHandler;
use Psr\Log\LoggerInterface;

class RequestLoggingMiddleware
{
    private LoggerInterface $logger;

    public function __construct(LoggerInterface $logger)
    {
        $this->logger = $logger;
    }

    public function __invoke(Request $request, RequestHandler $handler): Response
    {
        $this->logger->info('Request received', [
            'method' => $request->getMethod(),
            'uri' => (string) $request->getUri(),
            'ip' => $_SERVER['REMOTE_ADDR'] ?? 'unknown'
        ]);

        $response = $handler->handle($request);

        $this->logger->info('Response sent', [
            'status' => $response->getStatusCode()
        ]);

        return $response;
    }
}
```

Register middleware:

```php
$logger = require __DIR__ . '/../config/logging.php';
$app->add(new \Fauza\Template\Middleware\RequestLoggingMiddleware($logger));
```

## CORS Configuration

### CORS Middleware

Create CORS middleware for API endpoints:

```php
<?php

namespace Fauza\Template\Middleware;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Psr\Http\Server\RequestHandlerInterface as RequestHandler;

class CorsMiddleware
{
    public function __invoke(Request $request, RequestHandler $handler): Response
    {
        $response = $handler->handle($request);

        return $response
            ->withHeader('Access-Control-Allow-Origin', '*')
            ->withHeader('Access-Control-Allow-Headers', 'X-Requested-With, Content-Type, Accept, Origin, Authorization')
            ->withHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, PATCH, OPTIONS');
    }
}
```

Apply to API routes:

```php
$app->group('/api', function ($group) {
    // API routes...
})->add(new CorsMiddleware());
```

## Performance Configuration

### Enable OpCache (Production)

Add to your PHP configuration (php.ini):

```ini
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=10000
opcache.revalidate_freq=2
opcache.fast_shutdown=1
```

### Route Caching (Production)

Enable route caching for better performance:

```php
if ($_ENV['APP_ENV'] === 'production') {
    $routeCollector = $app->getRouteCollector();
    $routeCollector->setCacheFile(__DIR__ . '/../cache/routes.cache');
}
```

### Compression

Enable gzip compression:

```php
if ($_ENV['APP_ENV'] === 'production') {
    $app->add(new class {
        public function __invoke($request, $handler) {
            $response = $handler->handle($request);

            // Enable gzip compression
            if (!headers_sent()) {
                ob_start('ob_gzhandler');
            }

            return $response;
        }
    });
}
```

## Docker Configuration

### Environment Variables in Docker

**docker-compose.yml**:

```yaml
services:
  php:
    build: .
    environment:
      - APP_ENV=development
      - APP_DEBUG=true
      - DB_HOST=mysql
      - DB_PORT=3306
      - DB_NAME=slim_app
    volumes:
      - .:/var/www/html
    networks:
      - app_network

  mysql:
    image: mysql:8.0
    environment:
      - MYSQL_ROOT_PASSWORD=secret
      - MYSQL_DATABASE=slim_app
    ports:
      - "3306:3306"
    networks:
      - app_network
```

### Overriding with .env

```yaml
services:
  nginx:
    ports:
      - "${APP_PORT:-8000}:80"
```

## Configuration Best Practices

### 1. Never Hardcode Sensitive Data

```php
// Bad
$dbPassword = 'my_secret_password';

// Good
$dbPassword = $_ENV['DB_PASS'];
```

### 2. Use Defaults

```php
$appEnv = $_ENV['APP_ENV'] ?? 'production';
$debug = filter_var($_ENV['APP_DEBUG'] ?? false, FILTER_VALIDATE_BOOLEAN);
```

### 3. Validate Configuration

```php
$required = ['DB_HOST', 'DB_NAME', 'DB_USER', 'DB_PASS'];

foreach ($required as $key) {
    if (empty($_ENV[$key])) {
        throw new \RuntimeException("Missing required environment variable: {$key}");
    }
}
```

### 4. Type Cast Variables

```php
$port = (int) ($_ENV['APP_PORT'] ?? 8000);
$debug = filter_var($_ENV['APP_DEBUG'] ?? false, FILTER_VALIDATE_BOOLEAN);
$timeout = (float) ($_ENV['TIMEOUT'] ?? 30.0);
```

### 5. Document Configuration

Create comprehensive `.env.example`:

```env
# ==================================================
# APPLICATION CONFIGURATION
# ==================================================

# Environment: development, staging, production
APP_ENV=development

# Enable debug mode (true/false)
APP_DEBUG=true

# Application URL
APP_URL=http://localhost:8000

# ==================================================
# DATABASE CONFIGURATION
# ==================================================

# Database connection settings
DB_HOST=localhost
DB_PORT=3306
DB_NAME=your_database
DB_USER=your_username
DB_PASS=your_password

# ==================================================
# SESSION CONFIGURATION
# ==================================================

# Session lifetime in seconds (7200 = 2 hours)
SESSION_LIFETIME=7200

# Session cookie name
SESSION_NAME=slim_session
```

## Next Steps

- Set up [Database Integration](Database-Integration.md)
- Learn about [Docker Deployment](Docker-Deployment.md)
- Read [Best Practices & Security](Best-Practices.md)
- Review [FAQ & Troubleshooting](FAQ-and-Troubleshooting.md)
