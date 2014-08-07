### Good articles:
[PHP Security](http://phpsecurity.readthedocs.org/en/latest/Input-Validation.html)

[PHP isset() vs empty() vs is_null()](http://techtalk.virendrachandak.com/php-isset-vs-empty-vs-is_null/)

### How to use empty
[official empty manual](http://php.net/manual/en/function.empty.php)

`empty — Determine whether a variable is empty`
In other words, it will return true if the variable is an empty string, false, array(), NULL, “0?, 0, and an unset variable.

```php
$var = '';
empty($var); // true
$var = false;
empty($var); // true
$var = array();
empty($var); // true
$var = null;
empty($var); // true
$var = 0;
empty($var); // true

empty($noDeclare); // true
```

### How to use isset
[official isset manual](http://php.net/manual/en/function.isset.php)

`isset — Determine if a variable is set and is not NULL`

```php
isset($noDeclare); // false

$nullVar = null;
isset($nullVar); // false

$variable = array();
isset($variable); // true
isset($variable[0]); // false

$variable = array( 1 => 'xxx' );
isset($variable[0]); // false
isset($variable[1]); // true
isset($variable['1']); // true

// isset() can take more than one argument
$a = '';
$b = array();
isset($a, $b); // true

```