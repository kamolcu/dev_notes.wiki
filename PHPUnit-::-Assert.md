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
public static function assertNotContains($needle, $haystack, $message = '', 
$ignoreCase = false, $checkForObjectIdentity = true, 
$checkForNonObjectIdentity = false)
...
// Asserts that a haystack that is stored in a static attribute of a class
// or an attribute of an object does not contain a needle.
public static function assertAttributeNotContains($needle, $haystackAttributeName,
 $haystackClassOrObject, $message = '', $ignoreCase = false, 
$checkForObjectIdentity = true, $checkForNonObjectIdentity = false)
...
// Asserts that a haystack contains only values of a given type.
public static function assertContainsOnly($type, $haystack, 
$isNativeType = null, $message = '')
...
// Asserts that a haystack contains only instances of a given classname
public static function assertContainsOnlyInstancesOf($classname, $haystack, $message = '')
...
// Asserts that a haystack that is stored in a static attribute of a class
// or an attribute of an object contains only values of a given type.
public static function assertAttributeContainsOnly($type, $haystackAttributeName, 
$haystackClassOrObject, $isNativeType = null, $message = '')
...
// Asserts that a haystack does not contain only values of a given type.
public static function assertNotContainsOnly($type, $haystack, 
$isNativeType = null, $message = '')
...
// Asserts that a haystack that is stored in a static attribute of a class
// or an attribute of an object does not contain only values of a given
// type.
public static function assertAttributeNotContainsOnly($type, $haystackAttributeName, 
$haystackClassOrObject, $isNativeType = null, $message = '')
...
// Asserts the number of elements of an array, Countable or Traversable.
public static function assertCount($expectedCount, $haystack, $message = '')
...
// Asserts the number of elements of an array, Countable or Traversable
// that is stored in an attribute.
public static function assertAttributeCount($expectedCount, $haystackAttributeName, 
$haystackClassOrObject, $message = '')
...
// Asserts the number of elements of an array, Countable or Traversable.
public static function assertNotCount($expectedCount, $haystack, $message = '')
...
// Asserts the number of elements of an array, Countable or Traversable
// that is stored in an attribute.
public static function assertAttributeNotCount($expectedCount, $haystackAttributeName, 
$haystackClassOrObject, $message = '')
...
// Asserts that two variables are equal.
public static function assertEquals($expected, $actual, $message = '', 
$delta = 0.0, $maxDepth = 10, $canonicalize = false, $ignoreCase = false)
...
// Asserts that a variable is equal to an attribute of an object.
public static function assertAttributeEquals($expected, $actualAttributeName, 
$actualClassOrObject, $message = '', $delta = 0.0, $maxDepth = 10, 
$canonicalize = false, $ignoreCase = false)
...
// Asserts that two variables are not equal.
public static function assertNotEquals($expected, $actual, $message = '', 
$delta = 0.0, $maxDepth = 10, $canonicalize = false, $ignoreCase = false)
...
// Asserts that a variable is not equal to an attribute of an object.
public static function assertAttributeNotEquals($expected, $actualAttributeName, 
$actualClassOrObject, $message = '', $delta = 0.0, $maxDepth = 10, 
$canonicalize = false, $ignoreCase = false)
...
// Asserts that a variable is empty.
public static function assertEmpty($actual, $message = '')
...
// Asserts that a static attribute of a class or an attribute of an object
// is empty.
public static function assertAttributeEmpty($haystackAttributeName, 
$haystackClassOrObject, $message = '')
...
// Asserts that a variable is not empty.
public static function assertNotEmpty($actual, $message = '')
...
// Asserts that a static attribute of a class or an attribute of an object
// is not empty.
 public static function assertAttributeNotEmpty($haystackAttributeName, 
$haystackClassOrObject, $message = '')
...
// Asserts that a value is greater than another value.
public static function assertGreaterThan($expected, $actual, $message = '')
...
// Asserts that an attribute is greater than another value.
public static function assertAttributeGreaterThan($expected, 
$actualAttributeName, $actualClassOrObject, $message = '')
...
// Asserts that a value is greater than or equal to another value.
public static function assertGreaterThanOrEqual($expected, $actual, $message = '')
...
// Asserts that an attribute is greater than or equal to another value.
public static function assertAttributeGreaterThanOrEqual($expected, 
$actualAttributeName, $actualClassOrObject, $message = '')
...
// Asserts that a value is smaller than another value.
public static function assertLessThan($expected, $actual, $message = '')
...
// public static function assertAttributeLessThan($expected, 
$actualAttributeName, $actualClassOrObject, $message = '')
...
// Asserts that a value is smaller than or equal to another value.
public static function assertLessThanOrEqual($expected, $actual, $message = '')
...
// Asserts that an attribute is smaller than or equal to another value.
public static function assertAttributeLessThanOrEqual($expected, 
$actualAttributeName, $actualClassOrObject, $message = '')
...
// Asserts that the contents of one file is equal to the contents of another
// file.
public static function assertFileEquals($expected, $actual, $message = '', 
$canonicalize = false, $ignoreCase = false)
...
```