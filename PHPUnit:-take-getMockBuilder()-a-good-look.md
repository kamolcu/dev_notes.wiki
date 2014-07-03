There are three choices to get a mock object from MockBuilder class.
* getMock()
* getMockForTrait()
* getMockForAbstractClass()

Reference: Implementation of **PHPUnit_Framework_MockObject_MockBuilder** class
### PHPUnit_Framework_MockObject_MockBuilder -> getMock()
```php
    /**
     * Creates a mock object using a fluent interface.
     *
     * @return PHPUnit_Framework_MockObject_MockObject
     */
    public function getMock()
    {
        return $this->testCase->getMock(
          $this->type,
          $this->methods,
          $this->constructorArgs,
          $this->mockClassName,
          $this->originalConstructor,
          $this->originalClone,
          $this->autoload,
          $this->cloneArguments,
          $this->callOriginalMethods,
          $this->proxyTarget
        );
    }

```

### PHPUnit_Framework_MockObject_MockBuilder -> getMockForTrait()

```php
    /**
     * Creates a mock object for a trait using a fluent interface.
     *
     * @return PHPUnit_Framework_MockObject_MockObject
     */
    public function getMockForTrait()
    {
        return $this->testCase->getMockForTrait(
          $this->type,
          $this->constructorArgs,
          $this->mockClassName,
          $this->originalConstructor,
          $this->originalClone,
          $this->autoload,
          $this->methods,
          $this->cloneArguments
        );
    }
```

### PHPUnit_Framework_MockObject_MockBuilder -> getMockForAbstractClass()
```php
    /**
     * Creates a mock object for an abstract class using a fluent interface.
     *
     * @return PHPUnit_Framework_MockObject_MockObject
     */
    public function getMockForAbstractClass()
    {
        return $this->testCase->getMockForAbstractClass(
          $this->type,
          $this->constructorArgs,
          $this->mockClassName,
          $this->originalConstructor,
          $this->originalClone,
          $this->autoload,
          $this->methods,
          $this->cloneArguments
        );
    }
```
### Useful methods
* disableAutoload() - Disables the use of class autoloading while creating the mock object.
* disableOriginalConstructor() - Disables the invocation of the original constructor.

### Real life example
```php
$mysql_stub = $this->getMockBuilder('Pages_MySQL_Page')
                   ->setMethods(array('getByUrl'))
                   ->disableOriginalConstructor()
                   ->getMock();
```