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
// Asserts that the contents of one file is not equal to the contents of
// another file.
public static function assertFileNotEquals($expected, $actual, $message = '', 
$canonicalize = false, $ignoreCase = false)
...
// Asserts that the contents of a string is equal
// to the contents of a file.
public static function assertStringEqualsFile($expectedFile, 
$actualString, $message = '', $canonicalize = false, $ignoreCase = false)
...
// Asserts that the contents of a string is not equal
// to the contents of a file.
public static function assertStringNotEqualsFile($expectedFile, 
$actualString, $message = '', $canonicalize = false, $ignoreCase = false)
...
// Asserts that a file exists.
public static function assertFileExists($filename, $message = '')
...
// Asserts that a file does not exist.
public static function assertFileNotExists($filename, $message = '')
...
// Asserts that a condition is true.
public static function assertTrue($condition, $message = '')
...
// Asserts that a condition is not true.
public static function assertNotTrue($condition, $message = '')
...
// Asserts that a condition is false.
public static function assertFalse($condition, $message = '')
...
// Asserts that a condition is not false.
public static function assertNotFalse($condition, $message = '')
...
// Asserts that a variable is not null.
public static function assertNotNull($actual, $message = '')
...
// Asserts that a variable is null.
public static function assertNull($actual, $message = '')
// Asserts that a class has a specified attribute.
public static function assertClassHasAttribute($attributeName, 
$className, $message = '')
...
// Asserts that a class does not have a specified attribute.
public static function assertClassNotHasAttribute($attributeName, 
$className, $message = '')
...
// Asserts that a class has a specified static attribute.
public static function assertClassHasStaticAttribute($attributeName, 
$className, $message = '')
...
// Asserts that a class does not have a specified static attribute.
public static function assertClassNotHasStaticAttribute($attributeName, 
$className, $message = '')
...
// Asserts that an object has a specified attribute.
public static function assertObjectHasAttribute($attributeName, 
$object, $message = '')
...
// Asserts that an object does not have a specified attribute.
public static function assertObjectNotHasAttribute($attributeName, 
$object, $message = '')
...
// Asserts that two variables have the same type and value.
// Used on objects, it asserts that two variables reference
// the same object.
public static function assertSame($expected, $actual, $message = '')
...
// Asserts that a variable and an attribute of an object have the same type
// and value.
public static function assertAttributeSame($expected, $actualAttributeName, 
$actualClassOrObject, $message = '')
...
// Asserts that two variables do not have the same type and value.
// Used on objects, it asserts that two variables do not reference
// the same object.
public static function assertNotSame($expected, $actual, $message = '')
...
// Asserts that a variable and an attribute of an object do not have the
// same type and value.
public static function assertAttributeNotSame($expected, $actualAttributeName, 
$actualClassOrObject, $message = '')
...
// Asserts that a variable is of a given type.
public static function assertInstanceOf($expected, $actual, $message = '')
...
// Asserts that an attribute is of a given type.
public static function assertAttributeInstanceOf($expected, 
$attributeName, $classOrObject, $message = '')
...
// Asserts that a variable is not of a given type.
public static function assertNotInstanceOf($expected, $actual, $message = '')
...
// Asserts that an attribute is of a given type.
public static function assertAttributeNotInstanceOf($expected, 
$attributeName, $classOrObject, $message = '')
...
// Asserts that a variable is of a given type.
public static function assertInternalType($expected, $actual, $message = '')
...
// Asserts that an attribute is of a given type.
public static function assertAttributeInternalType($expected, 
$attributeName, $classOrObject, $message = '')
...
// Asserts that a variable is not of a given type.
public static function assertNotInternalType($expected, $actual, $message = '')
...
// Asserts that an attribute is of a given type.
public static function assertAttributeNotInternalType($expected, 
$attributeName, $classOrObject, $message = '')
...
// Asserts that a string matches a given regular expression.
public static function assertRegExp($pattern, $string, $message = '')
...
// Asserts that a string does not match a given regular expression.
public static function assertNotRegExp($pattern, $string, $message = '')
...
// Assert that the size of two arrays (or `Countable` or `Traversable` objects)
// is the same.
public static function assertSameSize($expected, $actual, $message = '')
...
// Assert that the size of two arrays (or `Countable` or `Traversable` objects)
// is not the same.
public static function assertNotSameSize($expected, $actual, $message = '')
...
// Asserts that a string matches a given format string.
public static function assertStringMatchesFormat($format, $string, $message = '')
...

```