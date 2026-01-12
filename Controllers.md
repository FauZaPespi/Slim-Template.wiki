# Controllers Guide

Controllers are the heart of your application's logic in Slim-Template. They receive requests, process data, and return responses.

## What is a Controller?

A controller is a PHP class that handles incoming HTTP requests and returns responses. Controllers act as intermediaries between routes and views, containing the business logic of your application.

## Controller Structure

### Basic Controller

All controllers in Slim-Template follow this structure:

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Slim\Views\PhpRenderer;

class MainController
{
    public function home(Request $req, Response $resp, array $args): Response
    {
        $renderer = new PhpRenderer("../view");
        $renderer->setLayout("layout.php");

        return $renderer->render($resp, "home.php", [
            "title" => "Home Page"
        ]);
    }

    public function api(Request $req, Response $resp, array $args): Response
    {
        $resp->getBody()->write("Hello from API!");
        return $resp;
    }
}
```

### Controller Method Signature

Every controller method must follow this signature:

```php
public function methodName(Request $req, Response $resp, array $args): Response
{
    // Your logic here
    return $resp;
}
```

**Parameters**:
- `Request $req` - Contains all request information (headers, body, query params)
- `Response $resp` - The response object to be returned
- `array $args` - Route parameters (e.g., user ID from `/user/{id}`)

**Return Type**:
- Must return a `Response` object
- Contains the HTTP response sent to the client

## Creating Controllers

### Step 1: Create the Controller File

Create a new file in `src/Controllers/`, e.g., `UserController.php`:

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Slim\Views\PhpRenderer;

class UserController
{
    // Controller methods go here
}
```

### Step 2: Add Controller Methods

Add methods to handle different actions:

```php
public function index(Request $req, Response $resp, array $args): Response
{
    // List all users
    $renderer = new PhpRenderer("../view");
    $renderer->setLayout("layout.php");

    $users = [
        ['id' => 1, 'name' => 'John Doe'],
        ['id' => 2, 'name' => 'Jane Smith']
    ];

    return $renderer->render($resp, "user/index.php", [
        "title" => "Users",
        "users" => $users
    ]);
}

public function show(Request $req, Response $resp, array $args): Response
{
    // Show a single user
    $userId = $args['id'];

    $renderer = new PhpRenderer("../view");
    $renderer->setLayout("layout.php");

    return $renderer->render($resp, "user/show.php", [
        "title" => "User Profile",
        "userId" => $userId
    ]);
}
```

### Step 3: Register Routes

Add routes in `config/web-routes.php`:

```php
use Fauza\Template\Controllers\UserController;

$app->get('/users', [UserController::class, 'index']);
$app->get('/users/{id}', [UserController::class, 'show']);
```

## Working with Requests

### Accessing Query Parameters

Query parameters are values passed in the URL (e.g., `?page=1&sort=name`).

```php
public function search(Request $req, Response $resp, array $args): Response
{
    $queryParams = $req->getQueryParams();

    $page = $queryParams['page'] ?? 1;
    $sort = $queryParams['sort'] ?? 'name';
    $search = $queryParams['q'] ?? '';

    // Use the parameters
    $results = $this->searchUsers($search, $page, $sort);

    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp, "user/search.php", [
        "title" => "Search Results",
        "results" => $results,
        "query" => $search
    ]);
}
```

### Handling POST Data

Access form data or JSON payloads:

```php
public function create(Request $req, Response $resp, array $args): Response
{
    $postData = $req->getParsedBody();

    $name = $postData['name'] ?? '';
    $email = $postData['email'] ?? '';

    // Validate and sanitize
    if (empty($name) || empty($email)) {
        $resp->getBody()->write("Name and email are required");
        return $resp->withStatus(400);
    }

    // Process the data (save to database, etc.)
    $userId = $this->saveUser($name, $email);

    // Redirect to the user profile
    return $resp
        ->withHeader('Location', '/users/' . $userId)
        ->withStatus(302);
}
```

### Accessing Route Parameters

Route parameters are extracted from the URL pattern:

```php
// Route: /users/{id}/posts/{postId}
public function showPost(Request $req, Response $resp, array $args): Response
{
    $userId = $args['id'];        // From {id}
    $postId = $args['postId'];    // From {postId}

    // Use the parameters
    $post = $this->getPost($userId, $postId);

    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp, "post/show.php", [
        "title" => "Post Details",
        "post" => $post
    ]);
}
```

### Accessing Headers

```php
public function apiEndpoint(Request $req, Response $resp, array $args): Response
{
    // Get a specific header
    $authHeader = $req->getHeaderLine('Authorization');

    // Get all headers
    $headers = $req->getHeaders();

    // Check if header exists
    if (!$req->hasHeader('Authorization')) {
        $resp->getBody()->write(json_encode(['error' => 'Unauthorized']));
        return $resp->withStatus(401)->withHeader('Content-Type', 'application/json');
    }

    // Process request...
    $resp->getBody()->write(json_encode(['status' => 'success']));
    return $resp->withHeader('Content-Type', 'application/json');
}
```

### Reading Request Body

For raw request bodies (useful for APIs):

```php
public function webhook(Request $req, Response $resp, array $args): Response
{
    $body = (string) $req->getBody();
    $data = json_decode($body, true);

    // Process webhook data
    $this->processWebhook($data);

    $resp->getBody()->write(json_encode(['received' => true]));
    return $resp->withHeader('Content-Type', 'application/json');
}
```

## Working with Responses

### Rendering Views

```php
public function dashboard(Request $req, Response $resp, array $args): Response
{
    $renderer = new PhpRenderer("../view");
    $renderer->setLayout("layout.php");

    return $renderer->render($resp, "dashboard.php", [
        "title" => "Dashboard",
        "user" => $this->getCurrentUser()
    ]);
}
```

### Returning JSON

```php
public function apiUsers(Request $req, Response $resp, array $args): Response
{
    $users = [
        ['id' => 1, 'name' => 'John Doe', 'email' => 'john@example.com'],
        ['id' => 2, 'name' => 'Jane Smith', 'email' => 'jane@example.com']
    ];

    $resp->getBody()->write(json_encode($users));
    return $resp->withHeader('Content-Type', 'application/json');
}
```

### Returning Plain Text

```php
public function healthCheck(Request $req, Response $resp, array $args): Response
{
    $resp->getBody()->write("OK");
    return $resp->withHeader('Content-Type', 'text/plain');
}
```

### Setting Status Codes

```php
public function notFound(Request $req, Response $resp, array $args): Response
{
    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp->withStatus(404), "errors/404.php", [
        "title" => "Page Not Found"
    ]);
}

public function created(Request $req, Response $resp, array $args): Response
{
    $resp->getBody()->write(json_encode(['message' => 'Created successfully']));
    return $resp
        ->withStatus(201)
        ->withHeader('Content-Type', 'application/json');
}
```

### Redirects

```php
public function oldPage(Request $req, Response $resp, array $args): Response
{
    return $resp
        ->withHeader('Location', '/new-page')
        ->withStatus(301); // Permanent redirect
}

public function afterLogin(Request $req, Response $resp, array $args): Response
{
    return $resp
        ->withHeader('Location', '/dashboard')
        ->withStatus(302); // Temporary redirect
}
```

### Setting Headers

```php
public function download(Request $req, Response $resp, array $args): Response
{
    $fileContent = file_get_contents('../storage/report.pdf');

    $resp->getBody()->write($fileContent);

    return $resp
        ->withHeader('Content-Type', 'application/pdf')
        ->withHeader('Content-Disposition', 'attachment; filename="report.pdf"')
        ->withHeader('Content-Length', strlen($fileContent));
}
```

## Advanced Controller Patterns

### Controller with Constructor

Use dependency injection through the constructor:

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Slim\Views\PhpRenderer;

class UserController
{
    private PhpRenderer $renderer;

    public function __construct()
    {
        $this->renderer = new PhpRenderer("../view");
        $this->renderer->setLayout("layout.php");
    }

    public function index(Request $req, Response $resp, array $args): Response
    {
        return $this->renderer->render($resp, "user/index.php", [
            "title" => "Users"
        ]);
    }

    public function show(Request $req, Response $resp, array $args): Response
    {
        return $this->renderer->render($resp, "user/show.php", [
            "title" => "User Profile"
        ]);
    }
}
```

### RESTful Controller

Full CRUD operations:

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Slim\Views\PhpRenderer;

class ProductController
{
    private PhpRenderer $renderer;

    public function __construct()
    {
        $this->renderer = new PhpRenderer("../view");
        $this->renderer->setLayout("layout.php");
    }

    // GET /products - List all products
    public function index(Request $req, Response $resp, array $args): Response
    {
        $products = $this->getAllProducts();

        return $this->renderer->render($resp, "product/index.php", [
            "title" => "Products",
            "products" => $products
        ]);
    }

    // GET /products/create - Show create form
    public function create(Request $req, Response $resp, array $args): Response
    {
        return $this->renderer->render($resp, "product/create.php", [
            "title" => "Create Product"
        ]);
    }

    // POST /products - Store new product
    public function store(Request $req, Response $resp, array $args): Response
    {
        $data = $req->getParsedBody();

        $productId = $this->saveProduct($data);

        return $resp
            ->withHeader('Location', '/products/' . $productId)
            ->withStatus(302);
    }

    // GET /products/{id} - Show single product
    public function show(Request $req, Response $resp, array $args): Response
    {
        $product = $this->getProduct($args['id']);

        return $this->renderer->render($resp, "product/show.php", [
            "title" => "Product Details",
            "product" => $product
        ]);
    }

    // GET /products/{id}/edit - Show edit form
    public function edit(Request $req, Response $resp, array $args): Response
    {
        $product = $this->getProduct($args['id']);

        return $this->renderer->render($resp, "product/edit.php", [
            "title" => "Edit Product",
            "product" => $product
        ]);
    }

    // PUT/POST /products/{id} - Update product
    public function update(Request $req, Response $resp, array $args): Response
    {
        $data = $req->getParsedBody();
        $this->updateProduct($args['id'], $data);

        return $resp
            ->withHeader('Location', '/products/' . $args['id'])
            ->withStatus(302);
    }

    // DELETE /products/{id} - Delete product
    public function delete(Request $req, Response $resp, array $args): Response
    {
        $this->deleteProduct($args['id']);

        return $resp
            ->withHeader('Location', '/products')
            ->withStatus(302);
    }

    // Helper methods
    private function getAllProducts(): array
    {
        // Fetch from database
        return [];
    }

    private function getProduct(int $id): array
    {
        // Fetch from database
        return [];
    }

    private function saveProduct(array $data): int
    {
        // Save to database
        return 1;
    }

    private function updateProduct(int $id, array $data): void
    {
        // Update database
    }

    private function deleteProduct(int $id): void
    {
        // Delete from database
    }
}
```

Register RESTful routes:
```php
$app->get('/products', [ProductController::class, 'index']);
$app->get('/products/create', [ProductController::class, 'create']);
$app->post('/products', [ProductController::class, 'store']);
$app->get('/products/{id}', [ProductController::class, 'show']);
$app->get('/products/{id}/edit', [ProductController::class, 'edit']);
$app->post('/products/{id}', [ProductController::class, 'update']);
$app->delete('/products/{id}', [ProductController::class, 'delete']);
```

### API Controller

JSON-only responses:

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;

class ApiController
{
    private function jsonResponse(Response $resp, array $data, int $status = 200): Response
    {
        $resp->getBody()->write(json_encode($data));
        return $resp
            ->withHeader('Content-Type', 'application/json')
            ->withStatus($status);
    }

    public function getUsers(Request $req, Response $resp, array $args): Response
    {
        $users = [
            ['id' => 1, 'name' => 'John'],
            ['id' => 2, 'name' => 'Jane']
        ];

        return $this->jsonResponse($resp, $users);
    }

    public function createUser(Request $req, Response $resp, array $args): Response
    {
        $data = $req->getParsedBody();

        // Validate
        if (empty($data['name'])) {
            return $this->jsonResponse($resp, [
                'error' => 'Name is required'
            ], 400);
        }

        // Create user
        $userId = $this->saveUser($data);

        return $this->jsonResponse($resp, [
            'message' => 'User created',
            'id' => $userId
        ], 201);
    }

    private function saveUser(array $data): int
    {
        // Save to database
        return 1;
    }
}
```

## Best Practices

### Keep Controllers Thin

Move business logic to service classes:

```php
// Bad: Fat controller
public function create(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();

    // Validation
    if (empty($data['email']) || !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
        // Handle error...
    }

    // Business logic
    $user = new User();
    $user->name = $data['name'];
    $user->email = $data['email'];
    $user->save();

    // Send email
    $mailer = new Mailer();
    $mailer->send($user->email, 'Welcome!', 'Welcome message...');

    // Return response...
}

// Good: Thin controller with service
public function create(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();

    try {
        $user = $this->userService->createUser($data);

        return $resp
            ->withHeader('Location', '/users/' . $user->id)
            ->withStatus(302);
    } catch (ValidationException $e) {
        return $this->renderer->render($resp, "user/create.php", [
            "title" => "Create User",
            "errors" => $e->getErrors(),
            "old" => $data
        ]);
    }
}
```

### Validate Input

Always validate and sanitize user input:

```php
public function store(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();

    // Validate
    $errors = [];

    if (empty($data['name'])) {
        $errors['name'] = 'Name is required';
    }

    if (empty($data['email']) || !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
        $errors['email'] = 'Valid email is required';
    }

    if (!empty($errors)) {
        return $this->renderer->render($resp, "user/create.php", [
            "title" => "Create User",
            "errors" => $errors,
            "old" => $data
        ]);
    }

    // Process valid data
    $userId = $this->saveUser($data);

    return $resp
        ->withHeader('Location', '/users/' . $userId)
        ->withStatus(302);
}
```

### Use Type Hints

Always use type hints for better code quality:

```php
public function show(Request $req, Response $resp, array $args): Response
{
    $userId = (int) $args['id']; // Cast to int

    $user = $this->getUser($userId);

    // ...
}

private function getUser(int $id): ?array
{
    // Return user or null
}
```

### Handle Errors Gracefully

```php
public function show(Request $req, Response $resp, array $args): Response
{
    $userId = (int) $args['id'];

    $user = $this->getUser($userId);

    if (!$user) {
        return $this->renderer->render($resp->withStatus(404), "errors/404.php", [
            "title" => "User Not Found"
        ]);
    }

    return $this->renderer->render($resp, "user/show.php", [
        "title" => "User Profile",
        "user" => $user
    ]);
}
```

## Next Steps

- Learn about [Views & Templates](Views-and-Templates.md)
- Understand [Routing](Routing.md) in detail
- Explore [Database Integration](Database-Integration.md)
- Read [Best Practices & Security](Best-Practices.md)
