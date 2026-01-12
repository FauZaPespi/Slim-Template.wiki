# FAQ & Troubleshooting

Common questions and solutions for Slim-Template.

## Frequently Asked Questions

### General Questions

#### Q: What is Slim-Template?

**A:** Slim-Template is a production-ready starter template for building PHP web applications using Slim Framework 4. It includes Docker support, PSR-4 autoloading, PHP-View templating, and a clean MVC architecture.

#### Q: What are the system requirements?

**A:**
- PHP 8.2 or higher
- Composer 2.0 or higher
- Docker & Docker Compose (optional but recommended)

#### Q: Is Slim-Template suitable for large applications?

**A:** Yes! While Slim-Template starts minimal, it's designed to scale. The clean architecture makes it easy to add features like:
- Database layers (PDO, Eloquent, Doctrine)
- Authentication systems
- API integrations
- Caching layers
- Queue systems

#### Q: Can I use Slim-Template for APIs?

**A:** Absolutely! Slim Framework is excellent for APIs. You can easily create RESTful APIs by returning JSON responses:

```php
public function apiUsers(Request $req, Response $resp, array $args): Response
{
    $users = User::all();
    $resp->getBody()->write(json_encode($users));
    return $resp->withHeader('Content-Type', 'application/json');
}
```

#### Q: How do I update Slim-Template?

**A:** Slim-Template is a starting point template, not a package. Once you clone it, you own the code. To get updates:

1. Keep dependencies updated:
```bash
composer update
```

2. Check the GitHub repository for new features and merge them manually.

#### Q: Can I use a different template engine?

**A:** Yes! You can replace PHP-View with:
- **Twig**: `composer require slim/twig-view`
- **Plates**: `composer require league/plates`
- **Blade**: `composer require jenssegers/blade`

#### Q: Does Slim-Template include authentication?

**A:** No, authentication is not included by default to keep the template lightweight. However, you can easily implement it using:
- PHP sessions (built-in)
- JWT tokens (`composer require firebase/php-jwt`)
- OAuth libraries

### Installation Questions

#### Q: Why do I get "composer: command not found"?

**A:** Composer is not installed or not in your PATH. Install Composer:

**Windows:** Download from [getcomposer.org](https://getcomposer.org/)

**macOS/Linux:**
```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

#### Q: Docker containers won't start, what should I do?

**A:** Try these steps:

1. Check if ports are available:
```bash
# Check if port 8000 is in use
lsof -i :8000  # macOS/Linux
netstat -ano | findstr :8000  # Windows
```

2. Rebuild containers:
```bash
docker-compose down
docker-compose up -d --build
```

3. Check logs for errors:
```bash
docker-compose logs
```

#### Q: How do I change the default port?

**A:** Create or edit `.env` file:
```env
APP_PORT=8080
```

Then restart:
```bash
docker-compose down
docker-compose up -d
```

Or for PHP built-in server:
```bash
php -S localhost:8080 -t public
```

### Development Questions

#### Q: How do I enable error messages?

**A:** Enable display errors in `public/index.php`:

```php
// Add these lines before $app->run()
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);

$app->addErrorMiddleware(true, true, true);
```

For production, log errors instead:
```php
$app->addErrorMiddleware(false, true, true);
```

#### Q: Where should I put my business logic?

**A:** Follow the thin controller pattern:

- **Controllers** (`src/Controllers/`) - Handle HTTP requests/responses
- **Services** (`src/Services/`) - Business logic
- **Models** (`src/Models/`) - Data models
- **Repositories** (`src/Repositories/`) - Database access

#### Q: How do I add middleware to specific routes?

**A:**

```php
$app->get('/admin', [AdminController::class, 'index'])
    ->add(new AuthMiddleware());

// Or to route groups
$app->group('/admin', function ($group) {
    $group->get('', [AdminController::class, 'dashboard']);
    $group->get('/users', [AdminController::class, 'users']);
})->add(new AuthMiddleware());
```

#### Q: Can I organize routes into multiple files?

**A:** Yes! Create separate route files:

**config/web-routes.php:**
```php
<?php
session_start();

require_once __DIR__ . '/routes/web.php';
require_once __DIR__ . '/routes/api.php';
require_once __DIR__ . '/routes/admin.php';
```

**config/routes/web.php:**
```php
<?php
$app->get('/', [MainController::class, 'home']);
$app->get('/about', [MainController::class, 'about']);
```

#### Q: How do I pass data from controller to view?

**A:** Pass data as an array to the `render()` method:

```php
return $renderer->render($resp, "user/profile.php", [
    "title" => "User Profile",
    "user" => $user,
    "posts" => $posts,
    "stats" => $stats
]);
```

Access in view:
```php
<h1><?= htmlspecialchars($title) ?></h1>
<p><?= htmlspecialchars($user['name']) ?></p>
```

### Database Questions

#### Q: How do I connect to a database?

**A:** See the [Database Integration](Database-Integration.md) guide. Quick example with PDO:

1. Add credentials to `.env`:
```env
DB_HOST=localhost
DB_NAME=myapp
DB_USER=root
DB_PASS=secret
```

2. Create connection helper in `config/database.php`:
```php
<?php
function getDbConnection(): PDO {
    $dsn = "mysql:host={$_ENV['DB_HOST']};dbname={$_ENV['DB_NAME']}";
    return new PDO($dsn, $_ENV['DB_USER'], $_ENV['DB_PASS']);
}
```

3. Use in controllers:
```php
$db = getDbConnection();
$stmt = $db->query("SELECT * FROM users");
$users = $stmt->fetchAll();
```

#### Q: Should I use PDO or Eloquent?

**A:**

**Use PDO if:**
- You want a lightweight solution
- You prefer writing SQL
- Your app has simple database needs

**Use Eloquent if:**
- You want an ORM with ActiveRecord pattern
- You need relationships between models
- You prefer query builders over SQL

Both are excellent choices!

#### Q: How do I run database migrations?

**A:** Slim doesn't include migrations. Options:

1. **Phinx** (Recommended):
```bash
composer require robmorgan/phinx
vendor/bin/phinx init
vendor/bin/phinx create CreateUsersTable
vendor/bin/phinx migrate
```

2. **Eloquent migrations**:
Create custom migration scripts (see [Database Integration](Database-Integration.md))

3. **Manual SQL scripts**:
```bash
mysql -u root -p myapp < migrations/001_create_users.sql
```

### View Questions

#### Q: How do I create a layout template?

**A:** See the [Views & Templates](Views-and-Templates.md) guide. Quick example:

**view/layout.php:**
```php
<!DOCTYPE html>
<html>
<head>
    <title><?= htmlspecialchars($title ?? 'My App') ?></title>
</head>
<body>
    <?= $content ?>
</body>
</html>
```

**In controller:**
```php
$renderer = new PhpRenderer("../view");
$renderer->setLayout("layout.php");
return $renderer->render($resp, "home.php", ["title" => "Home"]);
```

#### Q: Can I use a different layout for different pages?

**A:** Yes! Just call `setLayout()` with different layout files:

```php
// Admin pages
$renderer->setLayout("layouts/admin.php");

// Public pages
$renderer->setLayout("layouts/public.php");

// No layout
$renderer->setLayout(null);
```

#### Q: How do I include partial views?

**A:** Use PHP's `include`:

```php
<?php include __DIR__ . '/partials/header.php'; ?>

<main>
    Content here
</main>

<?php include __DIR__ . '/partials/footer.php'; ?>
```

## Troubleshooting

### Error: "Class not found"

**Symptoms:** `Fatal error: Uncaught Error: Class 'Fauza\Template\Controllers\MyController' not found`

**Solutions:**

1. **Check namespace**:
```php
<?php
namespace Fauza\Template\Controllers;  // Must match directory structure

class MyController { }
```

2. **Check file location**: Controller must be in `src/Controllers/MyController.php`

3. **Regenerate autoloader**:
```bash
composer dump-autoload
```

4. **Check composer.json**:
```json
{
    "autoload": {
        "psr-4": {
            "Fauza\\Template\\": "src/"
        }
    }
}
```

### Error: "Unable to connect to database"

**Symptoms:** `PDOException: SQLSTATE[HY000] [2002] Connection refused`

**Solutions:**

1. **Check database is running**:
```bash
# With Docker
docker-compose ps

# Without Docker
sudo systemctl status mysql  # Linux
brew services list  # macOS
```

2. **Verify credentials in `.env`**:
```env
DB_HOST=localhost  # or 'mysql' for Docker
DB_PORT=3306
DB_NAME=myapp
DB_USER=root
DB_PASS=secret
```

3. **Test connection**:
```bash
mysql -h localhost -u root -p myapp
```

4. **For Docker, use container name as host**:
```env
DB_HOST=mysql  # Not localhost!
```

### Error: "404 Not Found" on all routes except homepage

**Symptoms:** Homepage works, but `/users`, `/about`, etc. return 404

**Solutions:**

1. **Check web server configuration**

**Apache** - Create `.htaccess` in `public/`:
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]
```

**Nginx** - Ensure `try_files` directive:
```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

2. **Check routes are defined**:
```php
// In config/web-routes.php
$app->get('/users', [UserController::class, 'index']);
```

3. **Clear route cache** (if enabled):
```bash
rm cache/routes.cache
```

### Error: "Session not persisting"

**Symptoms:** Session data disappears between requests

**Solutions:**

1. **Ensure session_start() is called**:
```php
// In config/web-routes.php (before routes)
session_start();
```

2. **Check session save path**:
```bash
# Check current setting
php -i | grep session.save_path

# Set writable path
mkdir -p storage/sessions
chmod 777 storage/sessions
```

```php
// In public/index.php
ini_set('session.save_path', __DIR__ . '/../storage/sessions');
session_start();
```

3. **Check cookie settings**:
```php
ini_set('session.cookie_secure', 0);  // Disable for non-HTTPS testing
ini_set('session.cookie_httponly', 1);
```

### Error: "Permission denied" errors

**Symptoms:** `Warning: file_put_contents(): Permission denied`

**Solutions:**

**Linux/macOS:**
```bash
# Give write permissions
chmod -R 775 storage
chmod -R 775 cache

# Or with Docker
docker-compose exec -u root php chown -R www-data:www-data /var/www/html
```

**Windows:**
Right-click folder → Properties → Security → Edit → Add write permissions

### Error: "Composer install fails"

**Symptoms:** `Your requirements could not be resolved`

**Solutions:**

1. **Update Composer**:
```bash
composer self-update
```

2. **Clear cache**:
```bash
composer clear-cache
```

3. **Delete composer.lock and reinstall**:
```bash
rm composer.lock
composer install
```

4. **Check PHP version**:
```bash
php -v  # Must be 8.2+
```

### Error: "Docker build fails"

**Symptoms:** `ERROR [internal] load metadata for docker.io/library/php:8.2-fpm`

**Solutions:**

1. **Check internet connection**

2. **Restart Docker**:
```bash
# Linux
sudo systemctl restart docker

# macOS/Windows
# Restart Docker Desktop
```

3. **Pull image manually**:
```bash
docker pull php:8.2-fpm
docker pull nginx:alpine
```

4. **Check disk space**:
```bash
docker system df
docker system prune  # Clean up space
```

### Views not updating

**Symptoms:** Changes to view files don't appear in browser

**Solutions:**

1. **Clear browser cache** (Ctrl+Shift+R / Cmd+Shift+R)

2. **Disable view caching**:
```php
// In controller
$renderer = new PhpRenderer("../view");
// Don't set cache directory
```

3. **Check you're editing the right file**:
```bash
# Find the actual file being used
grep -r "unique text from page" view/
```

4. **Restart Docker containers**:
```bash
docker-compose restart
```

### Performance Issues

**Symptoms:** Application is slow

**Solutions:**

1. **Enable OpCache** (production):
```ini
; php.ini
opcache.enable=1
opcache.memory_consumption=128
```

2. **Optimize Composer autoloader**:
```bash
composer dump-autoload --optimize
```

3. **Check database queries**:
```php
// Avoid N+1 queries
$users = User::with('posts')->get();  // Good
$users = User::all();  // Bad if accessing $user->posts in loop
```

4. **Enable caching**:
```php
// Cache expensive operations
$data = cache('key', function() {
    return expensiveOperation();
}, 3600);
```

5. **Use pagination**:
```php
$users = User::paginate(20);  // Instead of all()
```

## Getting Help

### Official Resources

- **Slim Framework Documentation**: [slimframework.com](https://www.slimframework.com/)
- **PHP Documentation**: [php.net](https://www.php.net/)
- **Composer Documentation**: [getcomposer.org/doc](https://getcomposer.org/doc/)
- **Docker Documentation**: [docs.docker.com](https://docs.docker.com/)

### Community Support

- **GitHub Issues**: [github.com/FauZaPespi/Slim-Template/issues](https://github.com/FauZaPespi/Slim-Template/issues)
- **Slim Forum**: [discourse.slimframework.com](https://discourse.slimframework.com/)
- **Stack Overflow**: Tag questions with `slim-4` and `php`

### Reporting Bugs

When reporting bugs, include:

1. **Slim-Template version**
2. **PHP version**: `php -v`
3. **Operating system**
4. **Error messages** (full stack trace)
5. **Steps to reproduce**
6. **Expected vs actual behavior**

Example bug report:
```markdown
## Bug Report

**Environment:**
- Slim-Template: Latest
- PHP: 8.2.10
- OS: Ubuntu 22.04
- Docker: Yes

**Issue:**
Getting 500 error when trying to create a user

**Error Message:**
```
Fatal error: Uncaught TypeError: Cannot access offset...
```

**Steps to Reproduce:**
1. Go to /users/create
2. Fill in form
3. Submit
4. Error appears

**Expected:** User should be created
**Actual:** 500 error
```

## Additional Resources

- [Getting Started Guide](Getting-Started.md)
- [Installation Guide](Installation.md)
- [Controllers Guide](Controllers.md)
- [Views & Templates](Views-and-Templates.md)
- [Routing Guide](Routing.md)
- [Database Integration](Database-Integration.md)
- [Docker Deployment](Docker-Deployment.md)
- [Best Practices & Security](Best-Practices.md)

---

Can't find your answer? [Open an issue](https://github.com/FauZaPespi/Slim-Template/issues) on GitHub!
