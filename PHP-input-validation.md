### Good articles:
[PHP Security](http://phpsecurity.readthedocs.org/en/latest/Input-Validation.html)

### How to use isset
[isset manual](http://php.net/manual/en/function.isset.php)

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