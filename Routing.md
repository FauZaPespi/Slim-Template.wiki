# Routing Guide

Routing is the process of mapping HTTP requests to controller methods. Slim-Template uses Slim Framework's powerful routing system.

## Route Configuration

All routes are defined in `config/web-routes.php`.

### Basic Structure

```php
<?php

use Fauza\Template\Controllers\MainController;
use Fauza\Template\Controllers\UserController;

session_start();

// Define your routes here
$app->get('/', [ MainController::class, 'home' ]);
$app->get('/users', [ UserController::class, 'index' ]);
$app->post('/users', [ UserController::class, 'store' ]);
```

## HTTP Methods

Slim supports all standard HTTP methods.

### GET Requests

Used for retrieving data:

```php
$app->get('/products', [ ProductController::class, 'index' ]);
$app->get('/products/{id}', [ ProductController::class, 'show' ]);
```

### POST Requests

Used for creating new resources:

```php
$app->post('/products', [ ProductController::class, 'store' ]);
$app->post('/login', [ AuthController::class, 'login' ]);
```

### PUT/PATCH Requests

Used for updating resources:

```php
$app->put('/products/{id}', [ ProductController::class, 'update' ]);
$app->patch('/products/{id}', [ ProductController::class, 'partialUpdate' ]);
```

### DELETE Requests

Used for deleting resources:

```php
$app->delete('/products/{id}', [ ProductController::class, 'delete' ]);
```

### Multiple Methods

Handle multiple HTTP methods with one route:

```php
$app->map(['GET', 'POST'], '/contact', [ ContactController::class, 'contact' ]);
```

### Any Method

Respond to any HTTP method:

```php
$app->any('/webhook', [ WebhookController::class, 'handle' ]);
```

## Route Parameters

### Required Parameters

Capture values from the URL:

```php
// Route: /users/123
$app->get('/users/{id}', [ UserController::class, 'show' ]);
```

In your controller:

```php
public function show(Request $req, Response $resp, array $args): Response
{
    $userId = $args['id']; // "123"

    // Use the ID...
}
```

### Multiple Parameters

```php
// Route: /posts/5/comments/42
$app->get('/posts/{postId}/comments/{commentId}',
    [ CommentController::class, 'show' ]
);
```

In your controller:

```php
public function show(Request $req, Response $resp, array $args): Response
{
    $postId = $args['postId'];       // "5"
    $commentId = $args['commentId'];  // "42"

    // Use the parameters...
}
```

### Optional Parameters

Make parameters optional with `[...]`:

```php
// Matches: /archive or /archive/2024
$app->get('/archive[/{year}]', [ ArchiveController::class, 'index' ]);
```

In your controller:

```php
public function index(Request $req, Response $resp, array $args): Response
{
    $year = $args['year'] ?? date('Y'); // Use current year if not provided

    // Use the year...
}
```

Multiple optional parameters:

```php
// Matches: /archive, /archive/2024, /archive/2024/12
$app->get('/archive[/{year}[/{month}]]', [ ArchiveController::class, 'index' ]);
```

### Parameter Constraints

Limit parameter values using regular expressions:

```php
// ID must be numeric
$app->get('/users/{id:\d+}', [ UserController::class, 'show' ]);

// Slug must be alphanumeric with hyphens
$app->get('/posts/{slug:[a-z0-9-]+}', [ PostController::class, 'show' ]);

// Year must be 4 digits
$app->get('/archive/{year:\d{4}}', [ ArchiveController::class, 'year' ]);

// Multiple constraints
$app->get('/users/{id:\d+}/posts/{slug:[a-z0-9-]+}',
    [ PostController::class, 'userPost' ]
);
```

If the pattern doesn't match, Slim returns a 404 error automatically.

## Route Names

Assign names to routes for easier URL generation:

```php
$app->get('/users/{id}', [ UserController::class, 'show' ])
    ->setName('user.show');

$app->post('/users', [ UserController::class, 'store' ])
    ->setName('user.store');
```

Generate URLs using route names:

```php
public function someMethod(Request $req, Response $resp, array $args): Response
{
    $urlGenerator = $req->getAttribute('routeParser');

    // Generate URL for route with parameter
    $url = $urlGenerator->urlFor('user.show', ['id' => 123]);
    // Result: /users/123

    // Use in redirect
    return $resp
        ->withHeader('Location', $url)
        ->withStatus(302);
}
```

In views:

```php
<?php
$routeParser = $request->getAttribute('routeParser');
$userUrl = $routeParser->urlFor('user.show', ['id' => $user['id']]);
?>

<a href="<?= htmlspecialchars($userUrl) ?>">View Profile</a>
```

## Route Groups

Group related routes together to avoid repetition.

### Basic Groups

```php
$app->group('/admin', function ($group) {
    $group->get('', [ AdminController::class, 'dashboard' ]);
    $group->get('/users', [ AdminController::class, 'users' ]);
    $group->get('/settings', [ AdminController::class, 'settings' ]);
});

// Routes created:
// GET /admin
// GET /admin/users
// GET /admin/settings
```

### API Groups

```php
$app->group('/api', function ($group) {
    $group->get('/users', [ ApiController::class, 'users' ]);
    $group->get('/users/{id}', [ ApiController::class, 'user' ]);
    $group->post('/users', [ ApiController::class, 'createUser' ]);
    $group->put('/users/{id}', [ ApiController::class, 'updateUser' ]);
    $group->delete('/users/{id}', [ ApiController::class, 'deleteUser' ]);
});
```

### Nested Groups

```php
$app->group('/api', function ($group) {

    $group->group('/v1', function ($group) {
        $group->get('/users', [ ApiV1Controller::class, 'users' ]);
    });

    $group->group('/v2', function ($group) {
        $group->get('/users', [ ApiV2Controller::class, 'users' ]);
    });

});

// Routes created:
// GET /api/v1/users
// GET /api/v2/users
```

## Middleware

Middleware allows you to filter HTTP requests.

### Creating Middleware

**src/Middleware/AuthMiddleware.php**:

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
        // Check if user is authenticated
        if (!isset($_SESSION['user_id'])) {
            $response = new \Slim\Psr7\Response();
            $response->getBody()->write('Unauthorized');
            return $response->withStatus(401);
        }

        // Continue to the next middleware/controller
        $response = $handler->handle($request);
        return $response;
    }
}
```

### Applying Middleware to Routes

**Single route**:

```php
use Fauza\Template\Middleware\AuthMiddleware;

$app->get('/dashboard', [ DashboardController::class, 'index' ])
    ->add(new AuthMiddleware());
```

**Route group**:

```php
$app->group('/admin', function ($group) {
    $group->get('', [ AdminController::class, 'dashboard' ]);
    $group->get('/users', [ AdminController::class, 'users' ]);
})->add(new AuthMiddleware());
```

**Multiple middleware**:

```php
$app->get('/admin', [ AdminController::class, 'index' ])
    ->add(new RoleMiddleware('admin'))
    ->add(new AuthMiddleware());
```

Note: Middleware is executed in reverse order (last added runs first).

### Global Middleware

Apply middleware to all routes in `public/index.php`:

```php
$app->add(new \Fauza\Template\Middleware\LoggingMiddleware());
$app->add(new \Fauza\Template\Middleware\CorsMiddleware());
```

## Route Patterns

### RESTful Routes

Standard CRUD operations:

```php
// List all resources
$app->get('/products', [ ProductController::class, 'index' ])
    ->setName('products.index');

// Show create form
$app->get('/products/create', [ ProductController::class, 'create' ])
    ->setName('products.create');

// Store new resource
$app->post('/products', [ ProductController::class, 'store' ])
    ->setName('products.store');

// Show single resource
$app->get('/products/{id}', [ ProductController::class, 'show' ])
    ->setName('products.show');

// Show edit form
$app->get('/products/{id}/edit', [ ProductController::class, 'edit' ])
    ->setName('products.edit');

// Update resource
$app->put('/products/{id}', [ ProductController::class, 'update' ])
    ->setName('products.update');

// Delete resource
$app->delete('/products/{id}', [ ProductController::class, 'destroy' ])
    ->setName('products.destroy');
```

### Nested Resources

```php
// Posts belonging to a user
$app->get('/users/{userId}/posts', [ PostController::class, 'index' ]);
$app->get('/users/{userId}/posts/{postId}', [ PostController::class, 'show' ]);

// Comments belonging to a post
$app->get('/posts/{postId}/comments', [ CommentController::class, 'index' ]);
$app->post('/posts/{postId}/comments', [ CommentController::class, 'store' ]);
```

### API Versioning

```php
$app->group('/api/v1', function ($group) {
    $group->get('/users', [ ApiV1\UserController::class, 'index' ]);
    $group->get('/posts', [ ApiV1\PostController::class, 'index' ]);
});

$app->group('/api/v2', function ($group) {
    $group->get('/users', [ ApiV2\UserController::class, 'index' ]);
    $group->get('/posts', [ ApiV2\PostController::class, 'index' ]);
});
```

## Redirects

### Simple Redirects

```php
$app->get('/old-page', function (Request $req, Response $resp) {
    return $resp
        ->withHeader('Location', '/new-page')
        ->withStatus(301); // Permanent redirect
});
```

### Redirect from Controller

```php
public function oldProfile(Request $req, Response $resp, array $args): Response
{
    return $resp
        ->withHeader('Location', '/profile')
        ->withStatus(302); // Temporary redirect
}
```

## Error Handling

### Custom 404 Handler

In `public/index.php`:

```php
use Slim\Exception\HttpNotFoundException;

$app->map(['GET', 'POST', 'PUT', 'DELETE', 'PATCH'], '/{routes:.+}',
    function (Request $req, Response $resp) {
        throw new HttpNotFoundException($req);
    }
);
```

Or create a custom error handler:

```php
$errorMiddleware = $app->addErrorMiddleware(true, true, true);

$errorHandler = $errorMiddleware->getDefaultErrorHandler();
$errorHandler->registerErrorRenderer('text/html', function () {
    return new \Fauza\Template\Renderers\CustomErrorRenderer();
});
```

### Catching Exceptions

```php
public function riskyAction(Request $req, Response $resp, array $args): Response
{
    try {
        $result = $this->dangerousOperation();

        return $resp->withHeader('Content-Type', 'application/json')
                   ->getBody()->write(json_encode(['success' => true]));

    } catch (\Exception $e) {
        $resp->getBody()->write(json_encode([
            'error' => 'Something went wrong'
        ]));

        return $resp->withStatus(500)
                   ->withHeader('Content-Type', 'application/json');
    }
}
```

## Advanced Patterns

### Resource Controller Pattern

Create a helper to register all RESTful routes:

```php
function resourceRoutes($app, string $path, string $controller, string $name)
{
    $app->get("/{$path}", [$controller, 'index'])->setName("{$name}.index");
    $app->get("/{$path}/create", [$controller, 'create'])->setName("{$name}.create");
    $app->post("/{$path}", [$controller, 'store'])->setName("{$name}.store");
    $app->get("/{$path}/{id}", [$controller, 'show'])->setName("{$name}.show");
    $app->get("/{$path}/{id}/edit", [$controller, 'edit'])->setName("{$name}.edit");
    $app->put("/{$path}/{id}", [$controller, 'update'])->setName("{$name}.update");
    $app->delete("/{$path}/{id}", [$controller, 'destroy'])->setName("{$name}.destroy");
}

// Usage
resourceRoutes($app, 'products', ProductController::class, 'products');
resourceRoutes($app, 'users', UserController::class, 'users');
```

### Route Caching

For better performance in production, cache routes (requires additional setup):

```php
use Slim\Routing\RouteCollector;

$routeCollector = $app->getRouteCollector();
$routeCollector->setCacheFile('/path/to/cache/routes.cache');
```

### Subdomain Routing

Handle different subdomains:

```php
$app->get('/', function (Request $req, Response $resp) {
    $host = $req->getUri()->getHost();

    if ($host === 'api.example.com') {
        return $resp->withHeader('Location', '/api')->withStatus(302);
    }

    if ($host === 'admin.example.com') {
        return $resp->withHeader('Location', '/admin')->withStatus(302);
    }

    // Regular homepage
    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp, "home.php", ['title' => 'Home']);
});
```

## Best Practices

### Keep Routes Organized

```php
// Group by feature
$app->group('/users', function ($group) {
    // User routes...
});

$app->group('/products', function ($group) {
    // Product routes...
});

$app->group('/api', function ($group) {
    // API routes...
});
```

### Use Route Names

```php
// Instead of hardcoding URLs:
return $resp->withHeader('Location', '/users/123');

// Use route names:
$url = $routeParser->urlFor('users.show', ['id' => 123]);
return $resp->withHeader('Location', $url);
```

### Apply Constraints

```php
// Ensure IDs are numeric
$app->get('/users/{id:\d+}', [ UserController::class, 'show' ]);

// Validate slug format
$app->get('/posts/{slug:[a-z0-9-]+}', [ PostController::class, 'show' ]);
```

### Separate API and Web Routes

Consider splitting routes into separate files:

**config/web-routes.php**:
```php
<?php
session_start();

$app->get('/', [ MainController::class, 'home' ]);
$app->get('/about', [ MainController::class, 'about' ]);

require_once __DIR__ . '/api-routes.php';
```

**config/api-routes.php**:
```php
<?php

$app->group('/api', function ($group) {
    $group->get('/users', [ ApiController::class, 'users' ]);
    $group->get('/posts', [ ApiController::class, 'posts' ]);
});
```

### Document Your Routes

```php
/**
 * User Management Routes
 *
 * These routes handle all user-related operations including
 * registration, login, profile management, and user listing.
 */
$app->group('/users', function ($group) {
    // List all users (admin only)
    $group->get('', [ UserController::class, 'index' ]);

    // Show user profile
    $group->get('/{id:\d+}', [ UserController::class, 'show' ]);
});
```

## Testing Routes

### Manual Testing

```bash
# Test GET request
curl http://localhost:8000/users

# Test POST request
curl -X POST http://localhost:8000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'

# Test with parameters
curl http://localhost:8000/users/123

# Test DELETE request
curl -X DELETE http://localhost:8000/users/123
```

### Route List

Create a route to list all routes (development only):

```php
if ($_ENV['APP_ENV'] === 'development') {
    $app->get('/routes', function (Request $req, Response $resp) use ($app) {
        $routeCollector = $app->getRouteCollector();
        $routes = $routeCollector->getRoutes();

        $routeList = [];
        foreach ($routes as $route) {
            $routeList[] = [
                'methods' => implode(', ', $route->getMethods()),
                'pattern' => $route->getPattern(),
                'name' => $route->getName()
            ];
        }

        $resp->getBody()->write(json_encode($routeList, JSON_PRETTY_PRINT));
        return $resp->withHeader('Content-Type', 'application/json');
    });
}
```

## Common Routing Patterns

### Authentication Flow

```php
$app->get('/login', [ AuthController::class, 'showLogin' ]);
$app->post('/login', [ AuthController::class, 'login' ]);
$app->post('/logout', [ AuthController::class, 'logout' ]);
$app->get('/register', [ AuthController::class, 'showRegister' ]);
$app->post('/register', [ AuthController::class, 'register' ]);
```

### Blog Routes

```php
$app->get('/blog', [ BlogController::class, 'index' ]);
$app->get('/blog/{slug}', [ BlogController::class, 'show' ]);
$app->get('/blog/category/{category}', [ BlogController::class, 'category' ]);
$app->get('/blog/tag/{tag}', [ BlogController::class, 'tag' ]);
```

### E-commerce Routes

```php
$app->get('/shop', [ ShopController::class, 'index' ]);
$app->get('/shop/{category}', [ ShopController::class, 'category' ]);
$app->get('/product/{id}', [ ProductController::class, 'show' ]);
$app->post('/cart/add', [ CartController::class, 'add' ]);
$app->get('/cart', [ CartController::class, 'show' ]);
$app->get('/checkout', [ CheckoutController::class, 'index' ]);
$app->post('/checkout', [ CheckoutController::class, 'process' ]);
```

## Next Steps

- Learn about [Controllers](Controllers.md)
- Explore [Middleware](Best-Practices.md#middleware)
- Read [Configuration](Configuration.md)
- Implement [Database Integration](Database-Integration.md)
