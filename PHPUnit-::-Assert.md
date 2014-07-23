### Assert Methods from class PHPUnit_Framework_Assert
Reference: _PHPUnit version [4.1.4](https://github.com/sebastianbergmann/phpunit/releases/tag/4.1.4)_

```PHP
<?php
abstract class PHPUnit_Framework_Assert
...
// Asserts that an array has a specified key.
public static function assertArrayHasKey($key, $array, $message = '')
...
// Asserts that an array does not have a specified key.
public static function assertArrayNotHasKey($key, $array, $message = '')
...
// Asserts that a haystack contains a needle.
public static function assertContains($needle, $haystack, $message = '', 
$ignoreCase = false, $checkForObjectIdentity = true, 
$checkForNonObjectIdentity = false)
...
// Asserts that a haystack that is stored in a static attribute of a class
// or an attribute of an object contains a needle.
 public static function assertAttributeContains($needle, $haystackAttributeName, 
$haystackClassOrObject, $message = '', $ignoreCase = false,
$checkForObjectIdentity = true, $checkForNonObjectIdentity = false)
...
// Asserts that a haystack does not contain a needle.

// Asserts that a haystack that is stored in a static attribute of a class
// or an attribute of an object does not contain a needle.

// Asserts that a haystack contains only values of a given type.

// Asserts that a haystack contains only instances of a given classname


// Asserts that a haystack that is stored in a static attribute of a class
// or an attribute of an object contains only values of a given type.

// Asserts that a haystack does not contain only values of a given type.

// Asserts that a haystack that is stored in a static attribute of a class
// or an attribute of an object does not contain only values of a given
// type.

// Asserts that two variables are equal.

// Asserts that a variable is equal to an attribute of an object.

// Asserts that two variables are not equal.

// Asserts that a variable is not equal to an attribute of an object.

// Asserts that a variable is empty.

// Asserts that a static attribute of a class or an attribute of an object
// is empty.

// Asserts that a variable is not empty.

// Asserts that a static attribute of a class or an attribute of an object
// is not empty.

// Asserts that a value is greater than another value.

// Asserts that an attribute is greater than another value.


```