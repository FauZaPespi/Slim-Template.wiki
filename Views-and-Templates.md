# Views & Templates

Slim-Template uses PHP-View, a simple and efficient templating engine that uses plain PHP for rendering views.

## Introduction to PHP-View

PHP-View allows you to create templates using regular PHP syntax. There's no special template language to learn—if you know PHP, you already know how to create templates.

### Advantages
- No new syntax to learn
- Full PHP power in templates
- Fast rendering (no compilation needed)
- Easy debugging
- IDE support with autocompletion

## Basic View Rendering

### From a Controller

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Slim\Views\PhpRenderer;

class PageController
{
    public function about(Request $req, Response $resp, array $args): Response
    {
        // Create renderer instance
        $renderer = new PhpRenderer("../view");

        // Render a view with data
        return $renderer->render($resp, "about.php", [
            "title" => "About Us",
            "company" => "My Company"
        ]);
    }
}
```

### View File (view/about.php)

```php
<h1><?= htmlspecialchars($title) ?></h1>
<p>Welcome to <?= htmlspecialchars($company) ?>!</p>
```

## Master Layouts

Master layouts allow you to define a common structure for multiple pages.

### Creating a Layout

**view/layout.php**:
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= htmlspecialchars($title ?? 'My App') ?></title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <header>
        <nav>
            <a href="/">Home</a>
            <a href="/about">About</a>
            <a href="/contact">Contact</a>
        </nav>
    </header>

    <main>
        <?= $content ?>
    </main>

    <footer>
        <p>&copy; <?= date("Y") ?> My Company. All rights reserved.</p>
    </footer>

    <script src="/js/app.js"></script>
</body>
</html>
```

### Using a Layout

In your controller:

```php
public function home(Request $req, Response $resp, array $args): Response
{
    $renderer = new PhpRenderer("../view");

    // Set the layout file
    $renderer->setLayout("layout.php");

    return $renderer->render($resp, "home.php", [
        "title" => "Home Page",
        "message" => "Welcome to our website!"
    ]);
}
```

**view/home.php**:
```php
<div class="hero">
    <h1><?= htmlspecialchars($title) ?></h1>
    <p><?= htmlspecialchars($message) ?></p>
</div>

<section class="features">
    <h2>Our Features</h2>
    <ul>
        <li>Fast and lightweight</li>
        <li>Easy to use</li>
        <li>Modern PHP</li>
    </ul>
</section>
```

The `$content` variable in `layout.php` will contain the rendered content from `home.php`.

## Passing Data to Views

### Simple Variables

```php
return $renderer->render($resp, "profile.php", [
    "username" => "johndoe",
    "email" => "john@example.com",
    "age" => 30
]);
```

**view/profile.php**:
```php
<h1>User Profile</h1>
<p>Username: <?= htmlspecialchars($username) ?></p>
<p>Email: <?= htmlspecialchars($email) ?></p>
<p>Age: <?= htmlspecialchars($age) ?></p>
```

### Arrays

```php
return $renderer->render($resp, "products.php", [
    "title" => "Products",
    "products" => [
        ['id' => 1, 'name' => 'Product A', 'price' => 29.99],
        ['id' => 2, 'name' => 'Product B', 'price' => 39.99],
        ['id' => 3, 'name' => 'Product C', 'price' => 49.99]
    ]
]);
```

**view/products.php**:
```php
<h1><?= htmlspecialchars($title) ?></h1>

<div class="products">
    <?php foreach ($products as $product): ?>
        <div class="product">
            <h3><?= htmlspecialchars($product['name']) ?></h3>
            <p>Price: $<?= number_format($product['price'], 2) ?></p>
            <a href="/products/<?= $product['id'] ?>">View Details</a>
        </div>
    <?php endforeach; ?>
</div>
```

### Objects

```php
class User {
    public function __construct(
        public int $id,
        public string $name,
        public string $email
    ) {}
}

$user = new User(1, 'John Doe', 'john@example.com');

return $renderer->render($resp, "user.php", [
    "title" => "User Profile",
    "user" => $user
]);
```

**view/user.php**:
```php
<h1><?= htmlspecialchars($user->name) ?></h1>
<p>Email: <?= htmlspecialchars($user->email) ?></p>
<p>ID: <?= $user->id ?></p>
```

## Template Syntax

### Outputting Data

```php
<!-- Short echo tag (recommended) -->
<?= htmlspecialchars($variable) ?>

<!-- Regular PHP echo -->
<?php echo htmlspecialchars($variable); ?>
```

### Escaping Output

**Always escape user-generated content** to prevent XSS attacks:

```php
<!-- Escape text -->
<?= htmlspecialchars($userInput) ?>

<!-- Escape HTML attributes -->
<input type="text" value="<?= htmlspecialchars($value) ?>">

<!-- Escape URLs -->
<a href="<?= htmlspecialchars($url) ?>">Link</a>

<!-- Escape for JavaScript -->
<script>
    var userName = <?= json_encode($userName) ?>;
</script>
```

### Conditional Statements

```php
<?php if ($isLoggedIn): ?>
    <p>Welcome back, <?= htmlspecialchars($username) ?>!</p>
    <a href="/logout">Logout</a>
<?php else: ?>
    <p>Please log in to continue.</p>
    <a href="/login">Login</a>
<?php endif; ?>
```

Multiple conditions:

```php
<?php if ($role === 'admin'): ?>
    <a href="/admin">Admin Panel</a>
<?php elseif ($role === 'moderator'): ?>
    <a href="/moderate">Moderation</a>
<?php else: ?>
    <a href="/dashboard">Dashboard</a>
<?php endif; ?>
```

### Loops

**foreach loop**:

```php
<ul>
    <?php foreach ($items as $item): ?>
        <li><?= htmlspecialchars($item) ?></li>
    <?php endforeach; ?>
</ul>
```

With keys:

```php
<dl>
    <?php foreach ($data as $key => $value): ?>
        <dt><?= htmlspecialchars($key) ?></dt>
        <dd><?= htmlspecialchars($value) ?></dd>
    <?php endforeach; ?>
</dl>
```

**for loop**:

```php
<ul>
    <?php for ($i = 1; $i <= 10; $i++): ?>
        <li>Item <?= $i ?></li>
    <?php endfor; ?>
</ul>
```

**while loop**:

```php
<?php $counter = 0; ?>
<?php while ($counter < 5): ?>
    <p>Count: <?= $counter++ ?></p>
<?php endwhile; ?>
```

### Empty Collections

```php
<?php if (empty($products)): ?>
    <p>No products found.</p>
<?php else: ?>
    <div class="products">
        <?php foreach ($products as $product): ?>
            <div class="product">
                <h3><?= htmlspecialchars($product['name']) ?></h3>
            </div>
        <?php endforeach; ?>
    </div>
<?php endif; ?>
```

## Partial Views (Includes)

Break your views into reusable components.

### Creating Partials

**view/partials/header.php**:
```php
<header>
    <h1><?= htmlspecialchars($siteName) ?></h1>
    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
    </nav>
</header>
```

**view/partials/footer.php**:
```php
<footer>
    <p>&copy; <?= date("Y") ?> <?= htmlspecialchars($siteName) ?></p>
    <p>
        <a href="/privacy">Privacy Policy</a> |
        <a href="/terms">Terms of Service</a>
    </p>
</footer>
```

### Including Partials

**view/layout.php**:
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title><?= htmlspecialchars($title ?? 'My App') ?></title>
</head>
<body>
    <?php include __DIR__ . '/partials/header.php'; ?>

    <main>
        <?= $content ?>
    </main>

    <?php include __DIR__ . '/partials/footer.php'; ?>
</body>
</html>
```

### Passing Variables to Partials

```php
<?php
$navItems = [
    ['url' => '/', 'label' => 'Home'],
    ['url' => '/about', 'label' => 'About'],
    ['url' => '/contact', 'label' => 'Contact']
];
?>

<?php include __DIR__ . '/partials/nav.php'; ?>
```

**view/partials/nav.php**:
```php
<nav>
    <?php foreach ($navItems as $item): ?>
        <a href="<?= htmlspecialchars($item['url']) ?>">
            <?= htmlspecialchars($item['label']) ?>
        </a>
    <?php endforeach; ?>
</nav>
```

## Multiple Layouts

You can create different layouts for different sections of your site.

### Admin Layout

**view/layouts/admin.php**:
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title><?= htmlspecialchars($title ?? 'Admin Panel') ?></title>
    <link rel="stylesheet" href="/css/admin.css">
</head>
<body>
    <aside class="sidebar">
        <nav>
            <a href="/admin">Dashboard</a>
            <a href="/admin/users">Users</a>
            <a href="/admin/settings">Settings</a>
        </nav>
    </aside>

    <main class="admin-content">
        <?= $content ?>
    </main>

    <script src="/js/admin.js"></script>
</body>
</html>
```

### Using Different Layouts

```php
public function adminDashboard(Request $req, Response $resp, array $args): Response
{
    $renderer = new PhpRenderer("../view");
    $renderer->setLayout("layouts/admin.php");

    return $renderer->render($resp, "admin/dashboard.php", [
        "title" => "Admin Dashboard"
    ]);
}

public function publicPage(Request $req, Response $resp, array $args): Response
{
    $renderer = new PhpRenderer("../view");
    $renderer->setLayout("layouts/public.php");

    return $renderer->render($resp, "home.php", [
        "title" => "Home"
    ]);
}
```

## Working with Forms

### Creating Forms

**view/contact.php**:
```php
<h1>Contact Us</h1>

<?php if (isset($errors) && !empty($errors)): ?>
    <div class="errors">
        <ul>
            <?php foreach ($errors as $error): ?>
                <li><?= htmlspecialchars($error) ?></li>
            <?php endforeach; ?>
        </ul>
    </div>
<?php endif; ?>

<?php if (isset($success)): ?>
    <div class="success">
        <?= htmlspecialchars($success) ?>
    </div>
<?php endif; ?>

<form method="POST" action="/contact">
    <div>
        <label for="name">Name:</label>
        <input type="text" id="name" name="name"
               value="<?= htmlspecialchars($old['name'] ?? '') ?>">
    </div>

    <div>
        <label for="email">Email:</label>
        <input type="email" id="email" name="email"
               value="<?= htmlspecialchars($old['email'] ?? '') ?>">
    </div>

    <div>
        <label for="message">Message:</label>
        <textarea id="message" name="message"><?= htmlspecialchars($old['message'] ?? '') ?></textarea>
    </div>

    <button type="submit">Send</button>
</form>
```

### Handling Form Submissions

```php
public function contactSubmit(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();
    $errors = [];

    // Validation
    if (empty($data['name'])) {
        $errors[] = 'Name is required';
    }

    if (empty($data['email']) || !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
        $errors[] = 'Valid email is required';
    }

    if (empty($data['message'])) {
        $errors[] = 'Message is required';
    }

    $renderer = new PhpRenderer("../view");
    $renderer->setLayout("layout.php");

    if (!empty($errors)) {
        return $renderer->render($resp, "contact.php", [
            "title" => "Contact Us",
            "errors" => $errors,
            "old" => $data
        ]);
    }

    // Process the form (send email, save to database, etc.)
    $this->sendContactEmail($data);

    return $renderer->render($resp, "contact.php", [
        "title" => "Contact Us",
        "success" => "Thank you! Your message has been sent."
    ]);
}
```

## Helper Functions

Create reusable helper functions for common tasks.

### Creating a Helper File

**src/Helpers/view_helpers.php**:
```php
<?php

if (!function_exists('e')) {
    function e($string)
    {
        return htmlspecialchars($string, ENT_QUOTES, 'UTF-8');
    }
}

if (!function_exists('asset')) {
    function asset($path)
    {
        return '/' . ltrim($path, '/');
    }
}

if (!function_exists('url')) {
    function url($path)
    {
        return 'http://' . $_SERVER['HTTP_HOST'] . '/' . ltrim($path, '/');
    }
}

if (!function_exists('old')) {
    function old($key, $default = '')
    {
        return $_SESSION['old'][$key] ?? $default;
    }
}
```

### Loading Helpers

In `public/index.php`:
```php
<?php

require __DIR__ . '/../vendor/autoload.php';
require __DIR__ . '/../src/Helpers/view_helpers.php';

use Slim\Factory\AppFactory;

$app = AppFactory::create();
require_once '../config/web-routes.php';
$app->run();
```

### Using Helpers in Views

```php
<img src="<?= asset('images/logo.png') ?>" alt="Logo">

<a href="<?= url('about') ?>">About Us</a>

<p><?= e($userInput) ?></p>

<input type="text" name="name" value="<?= e(old('name')) ?>">
```

## Best Practices

### Always Escape Output

```php
<!-- Bad: XSS vulnerability -->
<p><?= $userInput ?></p>

<!-- Good: Escaped output -->
<p><?= htmlspecialchars($userInput) ?></p>
```

### Use Alternative Syntax

```php
<!-- Bad: Harder to read in templates -->
<ul>
<?php foreach ($items as $item) { ?>
    <li><?= htmlspecialchars($item) ?></li>
<?php } ?>
</ul>

<!-- Good: Cleaner alternative syntax -->
<ul>
    <?php foreach ($items as $item): ?>
        <li><?= htmlspecialchars($item) ?></li>
    <?php endforeach; ?>
</ul>
```

### Keep Logic Minimal

```php
<!-- Bad: Complex logic in view -->
<?php
$filteredUsers = array_filter($users, function($user) {
    return $user['age'] >= 18 && $user['status'] === 'active';
});
?>

<!-- Good: Logic in controller, simple display in view -->
<?php foreach ($activeAdults as $user): ?>
    <p><?= htmlspecialchars($user['name']) ?></p>
<?php endforeach; ?>
```

### Organize Views by Feature

```
view/
├── layout.php
├── home.php
├── user/
│   ├── index.php
│   ├── show.php
│   ├── create.php
│   └── edit.php
├── product/
│   ├── index.php
│   └── show.php
└── partials/
    ├── header.php
    ├── footer.php
    └── nav.php
```

### Use Consistent Naming

```php
// Controller
return $renderer->render($resp, "user/show.php", [...]);

// View file: view/user/show.php (matches controller path)
```

## Common Patterns

### Pagination

```php
<div class="pagination">
    <?php if ($currentPage > 1): ?>
        <a href="?page=<?= $currentPage - 1 ?>">Previous</a>
    <?php endif; ?>

    <?php for ($i = 1; $i <= $totalPages; $i++): ?>
        <?php if ($i === $currentPage): ?>
            <span class="current"><?= $i ?></span>
        <?php else: ?>
            <a href="?page=<?= $i ?>"><?= $i ?></a>
        <?php endif; ?>
    <?php endfor; ?>

    <?php if ($currentPage < $totalPages): ?>
        <a href="?page=<?= $currentPage + 1 ?>">Next</a>
    <?php endif; ?>
</div>
```

### Flash Messages

```php
<?php if (isset($_SESSION['flash'])): ?>
    <div class="flash <?= htmlspecialchars($_SESSION['flash']['type']) ?>">
        <?= htmlspecialchars($_SESSION['flash']['message']) ?>
    </div>
    <?php unset($_SESSION['flash']); ?>
<?php endif; ?>
```

### Breadcrumbs

```php
<nav class="breadcrumbs">
    <?php foreach ($breadcrumbs as $index => $crumb): ?>
        <?php if ($index === count($breadcrumbs) - 1): ?>
            <span><?= htmlspecialchars($crumb['label']) ?></span>
        <?php else: ?>
            <a href="<?= htmlspecialchars($crumb['url']) ?>">
                <?= htmlspecialchars($crumb['label']) ?>
            </a>
            <span> / </span>
        <?php endif; ?>
    <?php endforeach; ?>
</nav>
```

## Next Steps

- Learn about [Routing](Routing.md)
- Explore [Controllers](Controllers.md) in depth
- Read [Best Practices & Security](Best-Practices.md)
- Set up [Database Integration](Database-Integration.md)
