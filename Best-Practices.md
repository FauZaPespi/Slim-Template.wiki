# Best Practices & Security

Essential guidelines for building secure, maintainable applications with Slim-Template.

## Security Best Practices

### Input Validation

Always validate and sanitize user input before processing.

#### Validation Example

```php
public function store(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();
    $errors = [];

    // Required fields
    if (empty($data['name'])) {
        $errors['name'] = 'Name is required';
    }

    // Email validation
    if (empty($data['email'])) {
        $errors['email'] = 'Email is required';
    } elseif (!filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
        $errors['email'] = 'Email must be valid';
    }

    // String length
    if (strlen($data['name']) < 2 || strlen($data['name']) > 100) {
        $errors['name'] = 'Name must be between 2 and 100 characters';
    }

    // Numeric validation
    if (!empty($data['age']) && (!is_numeric($data['age']) || $data['age'] < 0 || $data['age'] > 150)) {
        $errors['age'] = 'Age must be a valid number between 0 and 150';
    }

    if (!empty($errors)) {
        $renderer = new PhpRenderer("../view");
        return $renderer->render($resp->withStatus(400), "user/create.php", [
            "title" => "Create User",
            "errors" => $errors,
            "old" => $data
        ]);
    }

    // Process valid data...
}
```

#### Using Respect Validation

Install validation library:
```bash
composer require respect/validation
```

Usage:
```php
use Respect\Validation\Validator as v;

$emailValidator = v::email();
$ageValidator = v::intVal()->between(0, 150);

if (!$emailValidator->validate($data['email'])) {
    $errors['email'] = 'Invalid email address';
}

if (!$ageValidator->validate($data['age'])) {
    $errors['age'] = 'Age must be between 0 and 150';
}
```

### Output Escaping (XSS Prevention)

**Always escape output** in views to prevent Cross-Site Scripting (XSS) attacks.

#### Escaping in Views

```php
<!-- Bad: XSS vulnerability -->
<h1><?= $title ?></h1>
<p><?= $userInput ?></p>

<!-- Good: Escaped output -->
<h1><?= htmlspecialchars($title, ENT_QUOTES, 'UTF-8') ?></h1>
<p><?= htmlspecialchars($userInput, ENT_QUOTES, 'UTF-8') ?></p>

<!-- In attributes -->
<input type="text" value="<?= htmlspecialchars($value, ENT_QUOTES, 'UTF-8') ?>">
<a href="<?= htmlspecialchars($url, ENT_QUOTES, 'UTF-8') ?>">Link</a>

<!-- In JavaScript -->
<script>
    var userName = <?= json_encode($userName) ?>;
</script>
```

#### Create a Helper Function

Add to `src/Helpers/functions.php`:

```php
if (!function_exists('e')) {
    function e($string)
    {
        return htmlspecialchars($string, ENT_QUOTES, 'UTF-8');
    }
}
```

Usage in views:
```php
<h1><?= e($title) ?></h1>
<p><?= e($userInput) ?></p>
```

### SQL Injection Prevention

**Always use prepared statements** for database queries.

```php
// Bad: SQL injection vulnerability
$email = $_POST['email'];
$query = "SELECT * FROM users WHERE email = '{$email}'";
$result = $db->query($query);

// Good: Prepared statement with positional parameters
$stmt = $db->prepare("SELECT * FROM users WHERE email = ?");
$stmt->execute([$email]);

// Good: Prepared statement with named parameters
$stmt = $db->prepare("SELECT * FROM users WHERE email = :email");
$stmt->execute(['email' => $email]);

// Good: Using Eloquent (automatically uses prepared statements)
$user = User::where('email', $email)->first();
```

### Password Security

#### Hashing Passwords

```php
// Hash password
$hashedPassword = password_hash($plainPassword, PASSWORD_DEFAULT);

// Verify password
if (password_verify($plainPassword, $hashedPassword)) {
    // Password is correct
}

// Check if rehashing is needed (after algorithm updates)
if (password_needs_rehash($hashedPassword, PASSWORD_DEFAULT)) {
    $newHash = password_hash($plainPassword, PASSWORD_DEFAULT);
    // Update database with new hash
}
```

#### Example Login Controller

```php
public function login(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();

    $user = User::where('email', $data['email'])->first();

    if (!$user || !password_verify($data['password'], $user->password)) {
        $renderer = new PhpRenderer("../view");
        return $renderer->render($resp, "auth/login.php", [
            "title" => "Login",
            "error" => "Invalid email or password",
            "email" => $data['email']
        ]);
    }

    // Set session
    $_SESSION['user_id'] = $user->id;
    $_SESSION['user_name'] = $user->name;

    return $resp->withHeader('Location', '/dashboard')->withStatus(302);
}
```

### CSRF Protection

Protect forms from Cross-Site Request Forgery attacks.

#### Generate CSRF Token

```php
// Add to src/Helpers/functions.php
function generateCsrfToken(): string
{
    if (!isset($_SESSION['csrf_token'])) {
        $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
    }
    return $_SESSION['csrf_token'];
}

function verifyCsrfToken(string $token): bool
{
    return isset($_SESSION['csrf_token']) && hash_equals($_SESSION['csrf_token'], $token);
}
```

#### In Views

```php
<form method="POST" action="/users">
    <input type="hidden" name="csrf_token" value="<?= e(generateCsrfToken()) ?>">

    <input type="text" name="name" required>
    <input type="email" name="email" required>

    <button type="submit">Create User</button>
</form>
```

#### In Controllers

```php
public function store(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();

    // Verify CSRF token
    if (!isset($data['csrf_token']) || !verifyCsrfToken($data['csrf_token'])) {
        $resp->getBody()->write('Invalid CSRF token');
        return $resp->withStatus(403);
    }

    // Process form...
}
```

#### CSRF Middleware

```php
<?php

namespace Fauza\Template\Middleware;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Psr\Http\Server\RequestHandlerInterface as RequestHandler;

class CsrfMiddleware
{
    public function __invoke(Request $request, RequestHandler $handler): Response
    {
        if (in_array($request->getMethod(), ['POST', 'PUT', 'DELETE', 'PATCH'])) {
            $body = $request->getParsedBody();
            $token = $body['csrf_token'] ?? '';

            if (!isset($_SESSION['csrf_token']) || !hash_equals($_SESSION['csrf_token'], $token)) {
                $response = new \Slim\Psr7\Response();
                $response->getBody()->write('Invalid CSRF token');
                return $response->withStatus(403);
            }
        }

        return $handler->handle($request);
    }
}
```

Apply to routes:
```php
$app->post('/users', [UserController::class, 'store'])
    ->add(new CsrfMiddleware());
```

### Session Security

Configure secure session settings:

```php
// In config/session.php
ini_set('session.cookie_httponly', 1);  // Prevent JavaScript access
ini_set('session.cookie_secure', 1);    // HTTPS only (production)
ini_set('session.cookie_samesite', 'Strict');  // CSRF protection
ini_set('session.use_strict_mode', 1);  // Reject uninitialized session IDs
ini_set('session.use_only_cookies', 1); // Don't use URL parameters

session_start();

// Regenerate session ID after login
session_regenerate_id(true);
```

### File Upload Security

Secure file upload handling:

```php
public function uploadAvatar(Request $req, Response $resp, array $args): Response
{
    $uploadedFiles = $req->getUploadedFiles();

    if (!isset($uploadedFiles['avatar'])) {
        $resp->getBody()->write('No file uploaded');
        return $resp->withStatus(400);
    }

    $uploadedFile = $uploadedFiles['avatar'];

    // Check for upload errors
    if ($uploadedFile->getError() !== UPLOAD_ERR_OK) {
        $resp->getBody()->write('Upload failed');
        return $resp->withStatus(400);
    }

    // Validate file type
    $allowedTypes = ['image/jpeg', 'image/png', 'image/gif'];
    $fileType = $uploadedFile->getClientMediaType();

    if (!in_array($fileType, $allowedTypes)) {
        $resp->getBody()->write('Invalid file type');
        return $resp->withStatus(400);
    }

    // Validate file size (e.g., max 5MB)
    if ($uploadedFile->getSize() > 5 * 1024 * 1024) {
        $resp->getBody()->write('File too large');
        return $resp->withStatus(400);
    }

    // Generate unique filename
    $extension = pathinfo($uploadedFile->getClientFilename(), PATHINFO_EXTENSION);
    $filename = bin2hex(random_bytes(16)) . '.' . $extension;

    // Move to upload directory (outside public directory)
    $uploadPath = __DIR__ . '/../../storage/uploads/' . $filename;
    $uploadedFile->moveTo($uploadPath);

    // Save filename to database
    // ...

    return $resp->withHeader('Location', '/profile')->withStatus(302);
}
```

### Environment Variables

Never hardcode sensitive information:

```php
// Bad
$dbPassword = 'my_secret_password';
$apiKey = '1234567890abcdef';

// Good
$dbPassword = $_ENV['DB_PASS'];
$apiKey = $_ENV['API_KEY'];
```

Always add `.env` to `.gitignore`:
```
.env
.env.local
.env.production
```

## Code Organization Best Practices

### Keep Controllers Thin

Move business logic to service classes:

```php
// Bad: Fat controller
public function createUser(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();

    // Validation
    $errors = [];
    if (empty($data['email'])) {
        $errors[] = 'Email required';
    }
    // ... more validation

    // Business logic
    $user = new User();
    $user->name = $data['name'];
    $user->email = $data['email'];
    $user->password = password_hash($data['password'], PASSWORD_DEFAULT);
    $user->save();

    // Send welcome email
    $mailer = new Mailer();
    $mailer->to($user->email)->send('welcome', ['name' => $user->name]);

    // Create default settings
    $settings = new Settings();
    $settings->user_id = $user->id;
    $settings->save();

    return $resp->withHeader('Location', '/users/' . $user->id)->withStatus(302);
}

// Good: Thin controller with service
public function createUser(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();

    try {
        $user = $this->userService->create($data);
        return $resp->withHeader('Location', '/users/' . $user->id)->withStatus(302);
    } catch (ValidationException $e) {
        return $this->renderError($resp, $e->getErrors(), $data);
    }
}
```

Service class (`src/Services/UserService.php`):

```php
<?php

namespace Fauza\Template\Services;

use Fauza\Template\Models\User;

class UserService
{
    private MailerService $mailer;
    private ValidationService $validator;

    public function __construct(MailerService $mailer, ValidationService $validator)
    {
        $this->mailer = $mailer;
        $this->validator = $validator;
    }

    public function create(array $data): User
    {
        // Validate
        $this->validator->validate($data, [
            'name' => 'required|min:2|max:100',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8'
        ]);

        // Create user
        $user = User::create([
            'name' => $data['name'],
            'email' => $data['email'],
            'password' => password_hash($data['password'], PASSWORD_DEFAULT)
        ]);

        // Send welcome email
        $this->mailer->sendWelcomeEmail($user);

        // Create default settings
        $this->createDefaultSettings($user);

        return $user;
    }

    private function createDefaultSettings(User $user): void
    {
        // Implementation...
    }
}
```

### Use Type Hints

```php
// Good: Type hints provide clarity and catch errors
public function getUser(int $id): ?User
{
    return User::find($id);
}

public function createUser(array $data): User
{
    return User::create($data);
}

public function sendEmail(User $user, string $template, array $data): bool
{
    // Implementation...
    return true;
}
```

### Use Repository Pattern

Separate data access logic:

```php
// src/Repositories/UserRepository.php
<?php

namespace Fauza\Template\Repositories;

use Fauza\Template\Models\User;

class UserRepository
{
    public function find(int $id): ?User
    {
        return User::find($id);
    }

    public function findByEmail(string $email): ?User
    {
        return User::where('email', $email)->first();
    }

    public function all(): array
    {
        return User::all()->toArray();
    }

    public function create(array $data): User
    {
        return User::create($data);
    }

    public function update(int $id, array $data): bool
    {
        return User::where('id', $id)->update($data);
    }

    public function delete(int $id): bool
    {
        return User::destroy($id);
    }

    public function activeUsers(): array
    {
        return User::where('status', 'active')->get()->toArray();
    }
}
```

### Error Handling

Implement consistent error handling:

```php
// Custom exception
class ValidationException extends \Exception
{
    private array $errors;

    public function __construct(array $errors)
    {
        parent::__construct('Validation failed');
        $this->errors = $errors;
    }

    public function getErrors(): array
    {
        return $this->errors;
    }
}

// In controller
try {
    $user = $this->userService->create($data);
    return $resp->withHeader('Location', '/users/' . $user->id)->withStatus(302);

} catch (ValidationException $e) {
    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp, "user/create.php", [
        "title" => "Create User",
        "errors" => $e->getErrors(),
        "old" => $data
    ]);

} catch (\Exception $e) {
    error_log($e->getMessage());

    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp->withStatus(500), "errors/500.php", [
        "title" => "Error",
        "message" => "An unexpected error occurred"
    ]);
}
```

### Use Constants

Define magic values as constants:

```php
// Bad
if ($user->role === 'admin') { }
if ($status === 1) { }

// Good
class UserRole
{
    public const ADMIN = 'admin';
    public const MODERATOR = 'moderator';
    public const USER = 'user';
}

class Status
{
    public const ACTIVE = 1;
    public const INACTIVE = 0;
    public const PENDING = 2;
}

if ($user->role === UserRole::ADMIN) { }
if ($status === Status::ACTIVE) { }
```

## Performance Best Practices

### Database Query Optimization

```php
// Bad: N+1 query problem
$users = User::all();
foreach ($users as $user) {
    echo $user->profile->bio; // Separate query for each user
}

// Good: Eager loading
$users = User::with('profile')->get();
foreach ($users as $user) {
    echo $user->profile->bio; // No additional queries
}

// Bad: Loading unnecessary data
$users = User::all();

// Good: Select only needed columns
$users = User::select('id', 'name', 'email')->get();

// Good: Pagination
$users = User::paginate(20);
```

### Caching

Implement caching for expensive operations:

```php
// Simple file-based caching helper
function cache(string $key, callable $callback, int $ttl = 3600)
{
    $cacheFile = __DIR__ . "/../cache/{$key}.cache";

    if (file_exists($cacheFile) && time() - filemtime($cacheFile) < $ttl) {
        return unserialize(file_get_contents($cacheFile));
    }

    $data = $callback();
    file_put_contents($cacheFile, serialize($data));

    return $data;
}

// Usage
$users = cache('all_users', function() {
    return User::all()->toArray();
}, 3600);
```

### Asset Optimization

Minimize and combine assets in production:

```html
<!-- Development -->
<link rel="stylesheet" href="/css/reset.css">
<link rel="stylesheet" href="/css/layout.css">
<link rel="stylesheet" href="/css/components.css">

<!-- Production -->
<link rel="stylesheet" href="/css/app.min.css">
```

### Enable Compression

In production Nginx configuration:

```nginx
gzip on;
gzip_vary on;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
```

## Testing Best Practices

### Unit Testing

```php
// tests/UserServiceTest.php
use PHPUnit\Framework\TestCase;

class UserServiceTest extends TestCase
{
    public function testCreateUser()
    {
        $service = new UserService();

        $data = [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123'
        ];

        $user = $service->create($data);

        $this->assertInstanceOf(User::class, $user);
        $this->assertEquals('John Doe', $user->name);
        $this->assertEquals('john@example.com', $user->email);
    }

    public function testCreateUserWithInvalidEmail()
    {
        $this->expectException(ValidationException::class);

        $service = new UserService();
        $service->create([
            'name' => 'John',
            'email' => 'invalid-email',
            'password' => 'password'
        ]);
    }
}
```

## Documentation Best Practices

### Code Comments

```php
/**
 * Create a new user account
 *
 * @param array $data User data including name, email, and password
 * @return User The created user instance
 * @throws ValidationException If validation fails
 * @throws \Exception If user creation fails
 */
public function createUser(array $data): User
{
    // Validate input data
    $this->validator->validate($data);

    // Hash password before storing
    $data['password'] = password_hash($data['password'], PASSWORD_DEFAULT);

    // Create user record
    return User::create($data);
}
```

### README Documentation

Keep README.md updated with:
- Installation instructions
- Configuration steps
- Usage examples
- API documentation
- Contribution guidelines

## Next Steps

- Review [FAQ & Troubleshooting](FAQ-and-Troubleshooting.md)
- Check [Docker Deployment](Docker-Deployment.md)
- Explore [Database Integration](Database-Integration.md)
