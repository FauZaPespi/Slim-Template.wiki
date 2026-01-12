# Database Integration

Learn how to integrate databases into your Slim-Template application using various methods and libraries.

## Database Options

Slim Framework doesn't include a database layer by default. You can choose from several popular PHP database libraries:

- **PDO** - PHP Data Objects (built-in, lightweight)
- **Illuminate Database** - Laravel's Eloquent ORM
- **Doctrine** - Full-featured ORM
- **Medoo** - Lightweight database framework

This guide covers PDO and Eloquent, the two most popular choices.

## Using PDO (Native PHP)

PDO is PHP's built-in database abstraction layer. It's lightweight and requires no additional dependencies.

### Setting Up PDO

#### 1. Configure Environment Variables

Add database settings to `.env`:

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=slim_app
DB_USER=root
DB_PASS=secret
DB_CHARSET=utf8mb4
```

#### 2. Create Database Configuration

Create `config/database.php`:

```php
<?php

function getDbConnection(): PDO
{
    $host = $_ENV['DB_HOST'] ?? 'localhost';
    $port = $_ENV['DB_PORT'] ?? 3306;
    $dbname = $_ENV['DB_NAME'] ?? '';
    $charset = $_ENV['DB_CHARSET'] ?? 'utf8mb4';

    $dsn = "mysql:host={$host};port={$port};dbname={$dbname};charset={$charset}";

    $options = [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES => false,
    ];

    try {
        return new PDO(
            $dsn,
            $_ENV['DB_USER'] ?? '',
            $_ENV['DB_PASS'] ?? '',
            $options
        );
    } catch (PDOException $e) {
        throw new PDOException($e->getMessage(), (int)$e->getCode());
    }
}
```

### Basic PDO Operations

#### SELECT Queries

```php
public function index(Request $req, Response $resp, array $args): Response
{
    $db = getDbConnection();

    // Fetch all users
    $stmt = $db->query("SELECT * FROM users ORDER BY created_at DESC");
    $users = $stmt->fetchAll();

    // Fetch single user
    $stmt = $db->prepare("SELECT * FROM users WHERE id = ?");
    $stmt->execute([123]);
    $user = $stmt->fetch();

    // Fetch with named parameters
    $stmt = $db->prepare("SELECT * FROM users WHERE email = :email");
    $stmt->execute(['email' => 'john@example.com']);
    $user = $stmt->fetch();

    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp, "user/index.php", [
        "title" => "Users",
        "users" => $users
    ]);
}
```

#### INSERT Queries

```php
public function store(Request $req, Response $resp, array $args): Response
{
    $data = $req->getParsedBody();
    $db = getDbConnection();

    $stmt = $db->prepare("
        INSERT INTO users (name, email, created_at)
        VALUES (:name, :email, NOW())
    ");

    $stmt->execute([
        'name' => $data['name'],
        'email' => $data['email']
    ]);

    $userId = $db->lastInsertId();

    return $resp
        ->withHeader('Location', '/users/' . $userId)
        ->withStatus(302);
}
```

#### UPDATE Queries

```php
public function update(Request $req, Response $resp, array $args): Response
{
    $userId = $args['id'];
    $data = $req->getParsedBody();
    $db = getDbConnection();

    $stmt = $db->prepare("
        UPDATE users
        SET name = :name, email = :email, updated_at = NOW()
        WHERE id = :id
    ");

    $stmt->execute([
        'id' => $userId,
        'name' => $data['name'],
        'email' => $data['email']
    ]);

    return $resp
        ->withHeader('Location', '/users/' . $userId)
        ->withStatus(302);
}
```

#### DELETE Queries

```php
public function delete(Request $req, Response $resp, array $args): Response
{
    $userId = $args['id'];
    $db = getDbConnection();

    $stmt = $db->prepare("DELETE FROM users WHERE id = ?");
    $stmt->execute([$userId]);

    return $resp
        ->withHeader('Location', '/users')
        ->withStatus(302);
}
```

### PDO Best Practices

#### Always Use Prepared Statements

```php
// Bad: SQL injection vulnerability
$email = $_POST['email'];
$stmt = $db->query("SELECT * FROM users WHERE email = '{$email}'");

// Good: Protected against SQL injection
$stmt = $db->prepare("SELECT * FROM users WHERE email = ?");
$stmt->execute([$email]);
```

#### Handle Errors Properly

```php
try {
    $db = getDbConnection();
    $stmt = $db->prepare("INSERT INTO users (name, email) VALUES (?, ?)");
    $stmt->execute([$name, $email]);

    return $resp->withHeader('Location', '/users')->withStatus(302);

} catch (PDOException $e) {
    // Log the error
    error_log($e->getMessage());

    // Show user-friendly error
    $renderer = new PhpRenderer("../view");
    return $renderer->render($resp->withStatus(500), "errors/500.php", [
        'title' => 'Database Error',
        'message' => 'Unable to save user'
    ]);
}
```

#### Use Transactions

```php
$db = getDbConnection();

try {
    $db->beginTransaction();

    // Insert user
    $stmt = $db->prepare("INSERT INTO users (name, email) VALUES (?, ?)");
    $stmt->execute([$name, $email]);
    $userId = $db->lastInsertId();

    // Insert related data
    $stmt = $db->prepare("INSERT INTO profiles (user_id, bio) VALUES (?, ?)");
    $stmt->execute([$userId, $bio]);

    $db->commit();

    return $resp->withHeader('Location', '/users/' . $userId)->withStatus(302);

} catch (PDOException $e) {
    $db->rollBack();
    throw $e;
}
```

## Using Eloquent ORM (Laravel's Database Layer)

Eloquent provides an elegant ActiveRecord implementation for working with databases.

### Installing Eloquent

```bash
composer require illuminate/database
```

### Setting Up Eloquent

#### 1. Create Database Configuration

Create `config/database.php`:

```php
<?php

use Illuminate\Database\Capsule\Manager as Capsule;

$capsule = new Capsule;

$capsule->addConnection([
    'driver'    => 'mysql',
    'host'      => $_ENV['DB_HOST'] ?? 'localhost',
    'port'      => $_ENV['DB_PORT'] ?? 3306,
    'database'  => $_ENV['DB_NAME'] ?? '',
    'username'  => $_ENV['DB_USER'] ?? '',
    'password'  => $_ENV['DB_PASS'] ?? '',
    'charset'   => 'utf8mb4',
    'collation' => 'utf8mb4_unicode_ci',
    'prefix'    => '',
]);

// Make this Capsule instance available globally
$capsule->setAsGlobal();

// Setup the Eloquent ORM
$capsule->bootEloquent();

return $capsule;
```

#### 2. Load Database Configuration

Update `public/index.php`:

```php
<?php

require __DIR__ . '/../vendor/autoload.php';

// Load environment
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/..');
$dotenv->load();

// Setup database
require __DIR__ . '/../config/database.php';

use Slim\Factory\AppFactory;

$app = AppFactory::create();
require_once '../config/web-routes.php';
$app->run();
```

### Creating Models

#### Basic Model

Create `src/Models/User.php`:

```php
<?php

namespace Fauza\Template\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $table = 'users';

    protected $fillable = [
        'name',
        'email',
        'password'
    ];

    protected $hidden = [
        'password'
    ];

    protected $casts = [
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
    ];
}
```

#### Model with Relationships

```php
<?php

namespace Fauza\Template\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $fillable = ['name', 'email', 'password'];

    // One-to-many relationship
    public function posts()
    {
        return $this->hasMany(Post::class);
    }

    // One-to-one relationship
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }

    // Many-to-many relationship
    public function roles()
    {
        return $this->belongsToMany(Role::class);
    }
}
```

```php
<?php

namespace Fauza\Template\Models;

use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    protected $fillable = ['user_id', 'title', 'content'];

    // Belongs to relationship
    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
```

### Eloquent Operations

#### Retrieving Records

```php
use Fauza\Template\Models\User;

// Get all users
$users = User::all();

// Get with conditions
$users = User::where('status', 'active')->get();

// Get single record
$user = User::find(123);
$user = User::where('email', 'john@example.com')->first();

// Get or fail (throws 404 if not found)
$user = User::findOrFail(123);

// Ordering
$users = User::orderBy('created_at', 'desc')->get();

// Limiting
$users = User::take(10)->get();

// Pagination
$users = User::paginate(15);
```

#### Creating Records

```php
use Fauza\Template\Models\User;

// Method 1: Create and save
$user = new User();
$user->name = 'John Doe';
$user->email = 'john@example.com';
$user->save();

// Method 2: Mass assignment
$user = User::create([
    'name' => 'John Doe',
    'email' => 'john@example.com'
]);

// Method 3: First or create
$user = User::firstOrCreate(
    ['email' => 'john@example.com'],
    ['name' => 'John Doe']
);
```

#### Updating Records

```php
// Method 1: Find and update
$user = User::find(123);
$user->name = 'Jane Doe';
$user->save();

// Method 2: Mass update
User::where('status', 'inactive')
    ->update(['status' => 'active']);

// Method 3: Update or create
User::updateOrCreate(
    ['email' => 'john@example.com'],
    ['name' => 'John Doe', 'status' => 'active']
);
```

#### Deleting Records

```php
// Find and delete
$user = User::find(123);
$user->delete();

// Delete by ID
User::destroy(123);

// Delete multiple
User::destroy([1, 2, 3]);

// Delete with conditions
User::where('status', 'inactive')->delete();
```

### Using Eloquent in Controllers

```php
<?php

namespace Fauza\Template\Controllers;

use Psr\Http\Message\ResponseInterface as Response;
use Psr\Http\Message\ServerRequestInterface as Request;
use Slim\Views\PhpRenderer;
use Fauza\Template\Models\User;

class UserController
{
    public function index(Request $req, Response $resp, array $args): Response
    {
        $users = User::orderBy('created_at', 'desc')->get();

        $renderer = new PhpRenderer("../view");
        $renderer->setLayout("layout.php");

        return $renderer->render($resp, "user/index.php", [
            "title" => "Users",
            "users" => $users->toArray()
        ]);
    }

    public function show(Request $req, Response $resp, array $args): Response
    {
        $user = User::with('posts')->findOrFail($args['id']);

        $renderer = new PhpRenderer("../view");
        $renderer->setLayout("layout.php");

        return $renderer->render($resp, "user/show.php", [
            "title" => "User Profile",
            "user" => $user->toArray()
        ]);
    }

    public function store(Request $req, Response $resp, array $args): Response
    {
        $data = $req->getParsedBody();

        try {
            $user = User::create([
                'name' => $data['name'],
                'email' => $data['email'],
                'password' => password_hash($data['password'], PASSWORD_DEFAULT)
            ]);

            return $resp
                ->withHeader('Location', '/users/' . $user->id)
                ->withStatus(302);

        } catch (\Exception $e) {
            $renderer = new PhpRenderer("../view");
            return $renderer->render($resp->withStatus(500), "errors/500.php", [
                'title' => 'Error',
                'message' => 'Unable to create user'
            ]);
        }
    }

    public function update(Request $req, Response $resp, array $args): Response
    {
        $user = User::findOrFail($args['id']);
        $data = $req->getParsedBody();

        $user->update([
            'name' => $data['name'],
            'email' => $data['email']
        ]);

        return $resp
            ->withHeader('Location', '/users/' . $user->id)
            ->withStatus(302);
    }

    public function delete(Request $req, Response $resp, array $args): Response
    {
        $user = User::findOrFail($args['id']);
        $user->delete();

        return $resp
            ->withHeader('Location', '/users')
            ->withStatus(302);
    }
}
```

## Query Builder

Both PDO and Eloquent support query builders for complex queries.

### PDO Query Builder Example

Create a simple query builder helper:

```php
class QueryBuilder
{
    private PDO $db;
    private string $table;
    private array $wheres = [];
    private array $bindings = [];
    private ?string $orderBy = null;
    private ?int $limit = null;

    public function __construct(PDO $db)
    {
        $this->db = $db;
    }

    public function table(string $table): self
    {
        $this->table = $table;
        return $this;
    }

    public function where(string $column, $value): self
    {
        $this->wheres[] = "{$column} = ?";
        $this->bindings[] = $value;
        return $this;
    }

    public function orderBy(string $column, string $direction = 'ASC'): self
    {
        $this->orderBy = "{$column} {$direction}";
        return $this;
    }

    public function limit(int $limit): self
    {
        $this->limit = $limit;
        return $this;
    }

    public function get(): array
    {
        $sql = "SELECT * FROM {$this->table}";

        if (!empty($this->wheres)) {
            $sql .= " WHERE " . implode(' AND ', $this->wheres);
        }

        if ($this->orderBy) {
            $sql .= " ORDER BY {$this->orderBy}";
        }

        if ($this->limit) {
            $sql .= " LIMIT {$this->limit}";
        }

        $stmt = $this->db->prepare($sql);
        $stmt->execute($this->bindings);

        return $stmt->fetchAll();
    }
}

// Usage
$db = getDbConnection();
$qb = new QueryBuilder($db);

$users = $qb->table('users')
    ->where('status', 'active')
    ->orderBy('created_at', 'DESC')
    ->limit(10)
    ->get();
```

### Eloquent Query Builder

```php
use Fauza\Template\Models\User;

// Complex queries
$users = User::where('status', 'active')
    ->where('age', '>', 18)
    ->orWhere('role', 'admin')
    ->orderBy('created_at', 'desc')
    ->limit(10)
    ->get();

// Joins
$users = User::join('profiles', 'users.id', '=', 'profiles.user_id')
    ->select('users.*', 'profiles.bio')
    ->get();

// Aggregates
$count = User::where('status', 'active')->count();
$max = User::max('age');
$avg = User::avg('score');

// Group by
$results = User::select('status', User::raw('count(*) as total'))
    ->groupBy('status')
    ->get();
```

## Database Migrations

### Creating Tables

Create a migration script:

```php
<?php
// migrations/create_users_table.php

require __DIR__ . '/../vendor/autoload.php';

// Load environment
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/..');
$dotenv->load();

// Setup database
require __DIR__ . '/../config/database.php';

use Illuminate\Database\Capsule\Manager as Capsule;

Capsule::schema()->create('users', function ($table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->string('password');
    $table->timestamps();
});

echo "Users table created successfully!\n";
```

Run migration:
```bash
php migrations/create_users_table.php
```

### Sample Migrations

**Posts table**:
```php
Capsule::schema()->create('posts', function ($table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->string('title');
    $table->text('content');
    $table->string('slug')->unique();
    $table->enum('status', ['draft', 'published'])->default('draft');
    $table->timestamps();
});
```

## Database Seeding

Create sample data for development:

```php
<?php
// seeders/UserSeeder.php

require __DIR__ . '/../vendor/autoload.php';

// Load environment and database
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/..');
$dotenv->load();
require __DIR__ . '/../config/database.php';

use Fauza\Template\Models\User;

// Create users
$users = [
    [
        'name' => 'John Doe',
        'email' => 'john@example.com',
        'password' => password_hash('password', PASSWORD_DEFAULT)
    ],
    [
        'name' => 'Jane Smith',
        'email' => 'jane@example.com',
        'password' => password_hash('password', PASSWORD_DEFAULT)
    ],
];

foreach ($users as $userData) {
    User::create($userData);
}

echo "Users seeded successfully!\n";
```

Run seeder:
```bash
php seeders/UserSeeder.php
```

## Best Practices

### 1. Use Connection Pooling

Reuse database connections:

```php
class Database
{
    private static ?PDO $instance = null;

    public static function getInstance(): PDO
    {
        if (self::$instance === null) {
            self::$instance = getDbConnection();
        }
        return self::$instance;
    }
}

// Usage
$db = Database::getInstance();
```

### 2. Always Validate Input

```php
$data = $req->getParsedBody();

if (empty($data['email']) || !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
    // Handle validation error
}
```

### 3. Use Timestamps

Always add timestamps to your tables:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    email VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 4. Index Important Columns

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_posts_user_id ON posts(user_id);
```

### 5. Handle Errors Gracefully

Never expose database errors to users in production.

## Next Steps

- Learn about [Docker Deployment](Docker-Deployment.md)
- Review [Best Practices & Security](Best-Practices.md)
- Check [FAQ & Troubleshooting](FAQ-and-Troubleshooting.md)
