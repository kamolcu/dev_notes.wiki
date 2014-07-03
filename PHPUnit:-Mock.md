References:
* [Test Doubles](http://phpunit.de/manual/current/en/test-doubles.html)

> Limitations
> Please note that final, private and static methods cannot be stubbed or mocked. They are ignored by PHPUnit's test double functionality and retain their original behavior.

### Get mock object using getMock()


```
<?php
require_once 'SomeClass.php';

class StubTest extends PHPUnit_Framework_TestCase
{
    public function testStub()
    {
        // Create a stub for the SomeClass class.
        $stub = $this->getMock('SomeClass');

        // Configure the stub.
        $stub->expects($this->any())
             ->method('doSomething')
             ->will($this->returnValue('foo'));

        // Calling $stub->doSomething() will now return
        // 'foo'.
        $this->assertEquals('foo', $stub->doSomething());
    }
}
?>
```

### Get mock object using getMockBuilder()

```
<?php
require_once 'SomeClass.php';

class StubTest extends PHPUnit_Framework_TestCase
{
    public function testStub()
    {
        // Create a stub for the SomeClass class.
        $stub = $this->getMockBuilder('SomeClass')
                     ->disableOriginalConstructor()
                     ->getMock();

        // Configure the stub.
        $stub->expects($this->any())
             ->method('doSomething')
             ->will($this->returnValue('foo'));

        // Calling $stub->doSomething() will now return
        // 'foo'.
        $this->assertEquals('foo', $stub->doSomething());
    }
}
?>
```

### Take a better look at expects()
1. **expects()** takes PHPUnit_Framework_MockObject_Matcher_Invocation as only argument.
2. Example of what can be used as the expects() argument:
    * $this->once() - expects a method is executed exactly once.
    * $this->never() - expects a method never be called.
    * $this->any() - expects a method will be called at any amount of time (0 to n).
    * $this->atLeastOnce() - expects a method will be called at 1 to n time.
    * $this->at($index) - expects a method will be invoked at the given $index.
    * $this->exactly($count) - expects a method will be executed exactly as $count time specified.
3. 