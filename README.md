# PHP Cheat Sheet

Comprehensive reference for PHP programming language covering syntax, web development features, object-oriented programming, and framework basics.

---

## Table of Contents
- [Basic Syntax](#basic-syntax)
- [Variables and Data Types](#variables-and-data-types)
- [Control Structures](#control-structures)
- [Functions](#functions)
- [Arrays](#arrays)
- [Object-Oriented Programming](#object-oriented-programming)
- [Error Handling](#error-handling)
- [File Handling](#file-handling)
- [Web Development](#web-development)
- [Database Operations](#database-operations)
- [Popular Functions](#popular-functions)
- [Framework Basics](#framework-basics)

---

## Basic Syntax

| Feature | Syntax | Example |
|---------|--------|---------|
| PHP Tags | `<?php ... ?>` | `<?php echo "Hello"; ?>` |
| Short Tags | `<? ... ?>` | `<? echo "Hello"; ?>` |
| Comments | `// single`, `/* multi */`, `# hash` | `// This is a comment` |
| Statement End | `;` | `echo "Hello";` |
| Case Sensitivity | Keywords insensitive, variables sensitive | `echo` vs `ECHO`, `$var` vs `$Var` |
| String Concatenation | `.` | `"Hello" . " World"` |

### Basic Structure
```php
<?php
// PHP code here
echo "Hello, World!";
?>

<!DOCTYPE html>
<html>
<head>
    <title>PHP Example</title>
</head>
<body>
    <h1><?php echo "Welcome to PHP!"; ?></h1>
</body>
</html>
```

## Variables and Data Types

### Variables
```php
<?php
// Variables start with $
$name = "John";
$age = 25;
$is_student = true;

// Variable variables
$var_name = "greeting";
$$var_name = "Hello"; // $greeting = "Hello"
echo $greeting; // Outputs: Hello

// Constants
define("PI", 3.14159);
const SITE_NAME = "My Website";

// Superglobals
echo $_GET['param'];     // GET parameters
echo $_POST['field'];    // POST data
echo $_SESSION['user'];  // Session data
echo $_COOKIE['pref'];   // Cookie data
echo $_SERVER['PHP_SELF']; // Server info
?>
```

### Data Types
```php
<?php
// String
$string = "Hello World";
$string2 = 'Single quotes';
$heredoc = <<<EOD
This is a heredoc string
with multiple lines
EOD;

$nowdoc = <<<'EOD'
This is a nowdoc string
Variables are not parsed: $string
EOD;

// Integer
$int = 123;
$hex = 0x7B;    // Hexadecimal
$octal = 0173;  // Octal
$binary = 0b1111011; // Binary

// Float
$float = 123.45;
$scientific = 1.23e2; // 123

// Boolean
$bool_true = true;
$bool_false = false;

// Array
$array = array(1, 2, 3);
$array2 = [1, 2, 3]; // Short syntax (PHP 5.4+)

// Object
class MyClass {}
$object = new MyClass();

// NULL
$null_var = null;

// Resource
$file = fopen("file.txt", "r");

// Check data type
var_dump($string);
echo gettype($int);
?>
```

### Type Casting
```php
<?php
$str = "123";
$int = (int)$str;       // Cast to integer
$float = (float)$str;   // Cast to float
$bool = (bool)$str;     // Cast to boolean
$array = (array)$str;   // Cast to array

// Type checking
if (is_string($str)) {
    echo "It's a string";
}

if (is_int($int)) {
    echo "It's an integer";
}
?>
```

## Control Structures

### Conditional Statements
```php
<?php
// If statement
if ($age >= 18) {
    echo "Adult";
} elseif ($age >= 13) {
    echo "Teenager";
} else {
    echo "Child";
}

// Ternary operator
$status = ($age >= 18) ? "Adult" : "Minor";

// Null coalescing operator (PHP 7+)
$username = $_GET['username'] ?? 'guest';

// Switch statement
switch ($grade) {
    case 'A':
        echo "Excellent";
        break;
    case 'B':
        echo "Good";
        break;
    case 'C':
        echo "Average";
        break;
    default:
        echo "Invalid grade";
        break;
}

// Alternative syntax
if ($condition):
    echo "True";
else:
    echo "False";
endif;
?>
```

### Loops
```php
<?php
// For loop
for ($i = 0; $i < 10; $i++) {
    echo $i . "<br>";
}

// While loop
$i = 0;
while ($i < 5) {
    echo $i;
    $i++;
}

// Do-while loop
$i = 0;
do {
    echo $i;
    $i++;
} while ($i < 5);

// Foreach loop
$colors = ["red", "green", "blue"];
foreach ($colors as $color) {
    echo $color . "<br>";
}

// Foreach with keys
$person = ["name" => "John", "age" => 25];
foreach ($person as $key => $value) {
    echo "$key: $value<br>";
}

// Alternative syntax
foreach ($colors as $color):
    echo $color . "<br>";
endforeach;
?>
```

## Functions

### Function Definition and Usage
```php
<?php
// Basic function
function greet($name) {
    return "Hello, " . $name . "!";
}

echo greet("Alice"); // Hello, Alice!

// Default parameters
function greet_with_default($name = "World") {
    return "Hello, " . $name . "!";
}

// Variable number of arguments
function sum(...$numbers) {
    return array_sum($numbers);
}

echo sum(1, 2, 3, 4, 5); // 15

// Type declarations (PHP 7+)
function add(int $a, int $b): int {
    return $a + $b;
}

// Pass by reference
function increment(&$value) {
    $value++;
}

$num = 5;
increment($num);
echo $num; // 6

// Anonymous functions (closures)
$multiply = function($a, $b) {
    return $a * $b;
};

echo $multiply(3, 4); // 12

// Arrow functions (PHP 7.4+)
$square = fn($n) => $n * $n;

// Variable scope
$global_var = "I'm global";

function test_scope() {
    global $global_var;
    echo $global_var;
}

// Static variables
function counter() {
    static $count = 0;
    $count++;
    echo $count;
}

counter(); // 1
counter(); // 2
?>
```

## Arrays

### Array Operations
```php
<?php
// Indexed arrays
$fruits = array("apple", "banana", "cherry");
$fruits2 = ["apple", "banana", "cherry"]; // Short syntax

// Associative arrays
$person = array(
    "name" => "John",
    "age" => 30,
    "city" => "New York"
);

// Mixed arrays
$mixed = [
    0 => "first",
    "key" => "value",
    1 => "second"
];

// Multi-dimensional arrays
$matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

// Array functions
$numbers = [3, 1, 4, 1, 5, 9];

// Add elements
array_push($fruits, "date");        // Add to end
array_unshift($fruits, "apricot");  // Add to beginning
$fruits[] = "elderberry";           // Add to end (shorthand)

// Remove elements
$last = array_pop($fruits);         // Remove from end
$first = array_shift($fruits);      // Remove from beginning
unset($fruits[1]);                  // Remove specific index

// Array information
echo count($fruits);                // Length
echo sizeof($fruits);               // Same as count
var_dump(array_keys($person));      // Get keys
var_dump(array_values($person));    // Get values
echo in_array("apple", $fruits);    // Check if value exists
echo array_key_exists("name", $person); // Check if key exists

// Array manipulation
sort($numbers);                     // Sort by value
rsort($numbers);                    // Reverse sort
asort($person);                     // Sort associative array by value
ksort($person);                     // Sort associative array by key
array_reverse($numbers);            // Reverse array
$slice = array_slice($numbers, 1, 3); // Extract slice
$merged = array_merge($fruits, $numbers); // Merge arrays

// Array searching and filtering
$filtered = array_filter($numbers, function($n) {
    return $n > 3;
});

$doubled = array_map(function($n) {
    return $n * 2;
}, $numbers);

$sum = array_reduce($numbers, function($carry, $item) {
    return $carry + $item;
}, 0);
?>
```

## Object-Oriented Programming

### Classes and Objects
```php
<?php
class Car {
    // Properties
    public $brand;
    private $model;
    protected $year;
    
    // Constructor
    public function __construct($brand, $model, $year) {
        $this->brand = $brand;
        $this->model = $model;
        $this->year = $year;
    }
    
    // Destructor
    public function __destruct() {
        echo "Car object destroyed";
    }
    
    // Methods
    public function start() {
        return "The " . $this->brand . " is starting";
    }
    
    public function getModel() {
        return $this->model;
    }
    
    protected function getYear() {
        return $this->year;
    }
    
    // Static method
    public static function getWheelCount() {
        return 4;
    }
    
    // Magic methods
    public function __toString() {
        return $this->brand . " " . $this->model;
    }
    
    public function __get($name) {
        return "Getting property: " . $name;
    }
    
    public function __set($name, $value) {
        echo "Setting $name to $value";
    }
}

// Create object
$car = new Car("Toyota", "Camry", 2023);
echo $car->brand;           // Toyota
echo $car->start();         // The Toyota is starting
echo Car::getWheelCount();  // 4 (static method)
echo $car;                  // Toyota Camry (toString)
?>
```

### Inheritance
```php
<?php
class Vehicle {
    protected $wheels;
    
    public function __construct($wheels) {
        $this->wheels = $wheels;
    }
    
    public function move() {
        return "Moving with " . $this->wheels . " wheels";
    }
}

class Motorcycle extends Vehicle {
    public function __construct() {
        parent::__construct(2); // Call parent constructor
    }
    
    public function move() {
        return "Riding fast with " . $this->wheels . " wheels";
    }
    
    public function wheelie() {
        return "Doing a wheelie!";
    }
}

$bike = new Motorcycle();
echo $bike->move();     // Riding fast with 2 wheels
echo $bike->wheelie();  // Doing a wheelie!
?>
```

### Interfaces and Abstract Classes
```php
<?php
// Interface
interface Drawable {
    public function draw();
    public function getArea();
}

// Abstract class
abstract class Shape implements Drawable {
    protected $color;
    
    public function __construct($color) {
        $this->color = $color;
    }
    
    public function getColor() {
        return $this->color;
    }
    
    // Abstract method must be implemented by child classes
    abstract public function getPerimeter();
}

class Circle extends Shape {
    private $radius;
    
    public function __construct($color, $radius) {
        parent::__construct($color);
        $this->radius = $radius;
    }
    
    public function draw() {
        return "Drawing a " . $this->color . " circle";
    }
    
    public function getArea() {
        return pi() * $this->radius * $this->radius;
    }
    
    public function getPerimeter() {
        return 2 * pi() * $this->radius;
    }
}

$circle = new Circle("red", 5);
echo $circle->draw();
?>
```

### Traits
```php
<?php
trait Logger {
    public function log($message) {
        echo "[LOG] " . date('Y-m-d H:i:s') . ": " . $message . "\n";
    }
}

trait Cache {
    private $cache = [];
    
    public function setCache($key, $value) {
        $this->cache[$key] = $value;
    }
    
    public function getCache($key) {
        return $this->cache[$key] ?? null;
    }
}

class UserService {
    use Logger, Cache;
    
    public function createUser($data) {
        $this->log("Creating user");
        // Create user logic
        $this->setCache("last_user", $data);
    }
}

$service = new UserService();
$service->createUser(["name" => "John"]);
?>
```

## Error Handling

### Exception Handling
```php
<?php
// Basic try-catch
try {
    $result = 10 / 0;
} catch (DivisionByZeroError $e) {
    echo "Error: " . $e->getMessage();
} catch (Exception $e) {
    echo "General error: " . $e->getMessage();
} finally {
    echo "This always executes";
}

// Custom exceptions
class CustomException extends Exception {
    public function __construct($message, $code = 0, Exception $previous = null) {
        parent::__construct($message, $code, $previous);
    }
    
    public function __toString() {
        return __CLASS__ . ": [{$this->code}]: {$this->message}\n";
    }
}

function riskyFunction($value) {
    if ($value < 0) {
        throw new CustomException("Value cannot be negative");
    }
    return sqrt($value);
}

try {
    echo riskyFunction(-1);
} catch (CustomException $e) {
    echo $e;
}

// Error handling
set_error_handler(function($severity, $message, $filename, $lineno) {
    throw new ErrorException($message, 0, $severity, $filename, $lineno);
});

// Exception handler
set_exception_handler(function($exception) {
    echo "Uncaught exception: " . $exception->getMessage() . "\n";
});
?>
```

## File Handling

### File Operations
```php
<?php
// Read file
$content = file_get_contents("file.txt");
$lines = file("file.txt"); // Read into array

// Write file
file_put_contents("output.txt", "Hello World");
file_put_contents("output.txt", "Appended text", FILE_APPEND);

// File operations
if (file_exists("file.txt")) {
    echo "File exists";
}

echo filesize("file.txt");      // File size in bytes
echo filemtime("file.txt");     // Last modified time
echo is_readable("file.txt");   // Check if readable
echo is_writable("file.txt");   // Check if writable

// Directory operations
$files = scandir(".");          // List directory contents
$files = glob("*.txt");         // Pattern matching

if (!is_dir("uploads")) {
    mkdir("uploads", 0755, true); // Create directory
}

// File handle operations
$handle = fopen("file.txt", "r");
if ($handle) {
    while (($line = fgets($handle)) !== false) {
        echo $line;
    }
    fclose($handle);
}

// CSV handling
$csv = fopen("data.csv", "r");
while (($row = fgetcsv($csv)) !== false) {
    print_r($row);
}
fclose($csv);

// Path information
$path_info = pathinfo("/path/to/file.txt");
echo $path_info['dirname'];     // /path/to
echo $path_info['basename'];    // file.txt
echo $path_info['extension'];   // txt
echo $path_info['filename'];    // file
?>
```

## Web Development

### HTTP Handling
```php
<?php
// GET and POST data
$name = $_GET['name'] ?? '';
$email = $_POST['email'] ?? '';

// Request method
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Handle POST request
}

// Headers
header('Content-Type: application/json');
header('Location: https://example.com');
header('HTTP/1.1 404 Not Found');

// Cookies
setcookie("username", "john", time() + 3600); // Expires in 1 hour
$username = $_COOKIE['username'] ?? '';

// Sessions
session_start();
$_SESSION['user_id'] = 123;
$user_id = $_SESSION['user_id'] ?? null;
session_destroy(); // End session

// File uploads
if (isset($_FILES['upload'])) {
    $file = $_FILES['upload'];
    if ($file['error'] === UPLOAD_ERR_OK) {
        $temp_name = $file['tmp_name'];
        $original_name = $file['name'];
        move_uploaded_file($temp_name, "uploads/" . $original_name);
    }
}

// URL manipulation
$url = parse_url("https://example.com/path?param=value");
echo $url['scheme'];    // https
echo $url['host'];      // example.com
echo $url['path'];      // /path
echo $url['query'];     // param=value

// Redirects
function redirect($url) {
    header("Location: $url");
    exit();
}

// Input sanitization
$clean_input = filter_input(INPUT_POST, 'email', FILTER_SANITIZE_EMAIL);
$valid_email = filter_var($email, FILTER_VALIDATE_EMAIL);

// HTML escaping
echo htmlspecialchars($user_input, ENT_QUOTES, 'UTF-8');
?>
```

### Form Handling
```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $errors = [];
    
    // Validate name
    $name = trim($_POST['name'] ?? '');
    if (empty($name)) {
        $errors['name'] = 'Name is required';
    }
    
    // Validate email
    $email = trim($_POST['email'] ?? '');
    if (empty($email)) {
        $errors['email'] = 'Email is required';
    } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        $errors['email'] = 'Invalid email format';
    }
    
    // Validate age
    $age = $_POST['age'] ?? '';
    if (!is_numeric($age) || $age < 1 || $age > 120) {
        $errors['age'] = 'Age must be between 1 and 120';
    }
    
    if (empty($errors)) {
        // Process form
        echo "Form submitted successfully!";
    }
}
?>

<!DOCTYPE html>
<html>
<body>
    <form method="POST">
        Name: <input type="text" name="name" value="<?php echo htmlspecialchars($name ?? ''); ?>">
        <?php if (isset($errors['name'])): ?>
            <span style="color: red;"><?php echo $errors['name']; ?></span>
        <?php endif; ?>
        <br>
        
        Email: <input type="email" name="email" value="<?php echo htmlspecialchars($email ?? ''); ?>">
        <?php if (isset($errors['email'])): ?>
            <span style="color: red;"><?php echo $errors['email']; ?></span>
        <?php endif; ?>
        <br>
        
        Age: <input type="number" name="age" value="<?php echo htmlspecialchars($age ?? ''); ?>">
        <?php if (isset($errors['age'])): ?>
            <span style="color: red;"><?php echo $errors['age']; ?></span>
        <?php endif; ?>
        <br>
        
        <input type="submit" value="Submit">
    </form>
</body>
</html>
```

## Database Operations

### PDO (PHP Data Objects)
```php
<?php
try {
    // Connect to database
    $pdo = new PDO('mysql:host=localhost;dbname=mydb', $username, $password);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    
    // Prepared statements (recommended)
    $stmt = $pdo->prepare("SELECT * FROM users WHERE age > :age");
    $stmt->bindParam(':age', $min_age);
    $min_age = 18;
    $stmt->execute();
    
    // Fetch results
    while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
        echo $row['name'] . " - " . $row['email'] . "<br>";
    }
    
    // Insert data
    $stmt = $pdo->prepare("INSERT INTO users (name, email, age) VALUES (?, ?, ?)");
    $stmt->execute(['John Doe', 'john@example.com', 25]);
    
    // Get last insert ID
    $last_id = $pdo->lastInsertId();
    
    // Update data
    $stmt = $pdo->prepare("UPDATE users SET age = :age WHERE id = :id");
    $stmt->execute(['age' => 26, 'id' => $last_id]);
    
    // Delete data
    $stmt = $pdo->prepare("DELETE FROM users WHERE id = ?");
    $stmt->execute([$last_id]);
    
    // Transactions
    $pdo->beginTransaction();
    try {
        // Multiple operations
        $pdo->exec("UPDATE accounts SET balance = balance - 100 WHERE id = 1");
        $pdo->exec("UPDATE accounts SET balance = balance + 100 WHERE id = 2");
        $pdo->commit();
    } catch (Exception $e) {
        $pdo->rollback();
        throw $e;
    }
    
} catch (PDOException $e) {
    echo "Database error: " . $e->getMessage();
}
?>
```

### MySQLi Extension
```php
<?php
// Procedural style
$connection = mysqli_connect("localhost", "username", "password", "database");

if (!$connection) {
    die("Connection failed: " . mysqli_connect_error());
}

$result = mysqli_query($connection, "SELECT * FROM users");

while ($row = mysqli_fetch_assoc($result)) {
    echo $row['name'] . "<br>";
}

mysqli_close($connection);

// Object-oriented style
$mysqli = new mysqli("localhost", "username", "password", "database");

if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

$stmt = $mysqli->prepare("SELECT name, email FROM users WHERE age > ?");
$stmt->bind_param("i", $age);
$age = 18;
$stmt->execute();
$result = $stmt->get_result();

while ($row = $result->fetch_assoc()) {
    echo $row['name'] . " - " . $row['email'] . "<br>";
}

$mysqli->close();
?>
```

## Popular Functions

### String Functions
```php
<?php
$str = "Hello World";

echo strlen($str);                  // 11 - length
echo strtoupper($str);             // HELLO WORLD
echo strtolower($str);             // hello world
echo ucfirst($str);                // Hello world
echo ucwords($str);                // Hello World
echo strpos($str, "World");        // 6 - position
echo substr($str, 0, 5);           // Hello - substring
echo str_replace("World", "PHP", $str); // Hello PHP
echo trim("  spaced  ");           // spaced - remove whitespace
echo explode(" ", $str);           // Split into array
echo implode("-", ["a", "b", "c"]); // a-b-c - join array

// Regular expressions
if (preg_match("/^[a-zA-Z]+$/", $str)) {
    echo "Only letters";
}

$cleaned = preg_replace("/[^a-zA-Z0-9]/", "", $str);
?>
```

### Array Functions
```php
<?php
$numbers = [3, 1, 4, 1, 5, 9, 2, 6];

echo min($numbers);                 // 1
echo max($numbers);                 // 9
echo array_sum($numbers);           // 31
echo array_product($numbers);       // Product of all
$unique = array_unique($numbers);   // Remove duplicates
$random = array_rand($numbers, 3);  // Random keys
shuffle($numbers);                  // Randomize order

// Array searching
$key = array_search(4, $numbers);   // Find key of value
$exists = in_array(5, $numbers);    // Check if value exists

// Array slicing and splicing
$slice = array_slice($numbers, 2, 3); // Extract portion
array_splice($numbers, 2, 1, [10, 11]); // Remove and replace

// Functional programming
$evens = array_filter($numbers, fn($n) => $n % 2 === 0);
$doubled = array_map(fn($n) => $n * 2, $numbers);
$sum = array_reduce($numbers, fn($carry, $n) => $carry + $n, 0);
?>
```

### Date and Time Functions
```php
<?php
// Current timestamp
echo time();                        // Unix timestamp
echo date("Y-m-d H:i:s");          // 2023-12-01 14:30:00
echo date("l, F j, Y");            // Friday, December 1, 2023

// Create specific date
$timestamp = mktime(14, 30, 0, 12, 1, 2023); // Hour, minute, second, month, day, year
echo date("Y-m-d", $timestamp);

// DateTime class (recommended)
$date = new DateTime();
echo $date->format('Y-m-d H:i:s');

$date->add(new DateInterval('P1D')); // Add 1 day
$date->sub(new DateInterval('PT1H')); // Subtract 1 hour

// Parse date string
$date = DateTime::createFromFormat('m/d/Y', '12/01/2023');

// Timezones
$date = new DateTime('now', new DateTimeZone('America/New_York'));
$date->setTimezone(new DateTimeZone('Europe/London'));

// Date difference
$date1 = new DateTime('2023-01-01');
$date2 = new DateTime('2023-12-31');
$diff = $date1->diff($date2);
echo $diff->days . " days";
?>
```

## Framework Basics

### Laravel Basics
```php
<?php
// Routes (routes/web.php)
Route::get('/', function () {
    return view('welcome');
});

Route::get('/users/{id}', function ($id) {
    return "User ID: " . $id;
});

Route::post('/users', 'UserController@store');

// Controller
class UserController extends Controller {
    public function index() {
        $users = User::all();
        return view('users.index', compact('users'));
    }
    
    public function store(Request $request) {
        $request->validate([
            'name' => 'required|max:255',
            'email' => 'required|email|unique:users',
        ]);
        
        User::create($request->only(['name', 'email']));
        return redirect('/users')->with('success', 'User created!');
    }
}

// Model (Eloquent ORM)
class User extends Model {
    protected $fillable = ['name', 'email'];
    
    public function posts() {
        return $this->hasMany(Post::class);
    }
}

// Blade template (resources/views/users/index.blade.php)
/*
@extends('layouts.app')

@section('content')
    <h1>Users</h1>
    @foreach($users as $user)
        <p>{{ $user->name }} - {{ $user->email }}</p>
    @endforeach
@endsection
*/
?>
```

### Symfony Basics
```php
<?php
// Controller
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

class UserController {
    /**
     * @Route("/users", name="user_list")
     */
    public function list(): Response {
        // Logic here
        return new Response('User list');
    }
    
    /**
     * @Route("/users/{id}", name="user_show", requirements={"id"="\d+"})
     */
    public function show(int $id): Response {
        return new Response("User ID: " . $id);
    }
}

// Dependency Injection
class UserService {
    private $entityManager;
    
    public function __construct(EntityManagerInterface $entityManager) {
        $this->entityManager = $entityManager;
    }
}

// Doctrine Entity
/**
 * @Entity
 * @Table(name="users")
 */
class User {
    /**
     * @Id
     * @GeneratedValue
     * @Column(type="integer")
     */
    private $id;
    
    /**
     * @Column(type="string", length=255)
     */
    private $name;
    
    // Getters and setters...
}
?>
```

### CodeIgniter Basics
```php
<?php
// Controller
class Users extends CI_Controller {
    public function __construct() {
        parent::__construct();
        $this->load->model('User_model');
        $this->load->helper('url');
    }
    
    public function index() {
        $data['users'] = $this->User_model->get_all_users();
        $this->load->view('users/index', $data);
    }
    
    public function create() {
        $this->load->library('form_validation');
        $this->form_validation->set_rules('name', 'Name', 'required');
        $this->form_validation->set_rules('email', 'Email', 'required|valid_email');
        
        if ($this->form_validation->run()) {
            $this->User_model->create_user($this->input->post());
            redirect('users');
        } else {
            $this->load->view('users/create');
        }
    }
}

// Model
class User_model extends CI_Model {
    public function get_all_users() {
        return $this->db->get('users')->result();
    }
    
    public function create_user($data) {
        return $this->db->insert('users', $data);
    }
    
    public function get_user($id) {
        return $this->db->get_where('users', array('id' => $id))->row();
    }
}
?>
```

---

## Resources
- [PHP Official Documentation](https://www.php.net/docs.php)
- [PHP The Right Way](https://phptherightway.com/)
- [Laravel Documentation](https://laravel.com/docs)
- [Symfony Documentation](https://symfony.com/doc)
- [Composer Package Manager](https://getcomposer.org/)

---
*Originally compiled from various sources. Contributions welcome!*