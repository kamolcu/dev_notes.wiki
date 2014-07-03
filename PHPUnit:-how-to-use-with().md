Reference: **PHPUnit_Framework_MockObject_Builder_InvocationMocker** class

There are two common ways to use **with**

* with()
* withAnyParameters()

### Real life example
```php
    // Set up the expectation for the update() method
    // to be called only once and with the string 'something'
    // as its parameter.
    $observer->expects($this->once())
             ->method('update')
             ->with($this->equalTo('something'));
    // OR
    $observer->expects($this->once())
             ->method('update')
             ->with('something');

    // Multiple arguments
    // arg1 => must more than 0
    // arg2 => string contains 'Something'
    // arg3 => can be anything (also null value)
    $observer->expects($this->once())
             ->method('reportError')
             ->with($this->greaterThan(0),
                    $this->stringContains('Something'),
                    $this->anything());

    // Loosely check argument
    // can use withAnyParameters()
    $observer->expects($this->once())
             ->method('reportError')
             ->withAnyParameters();

```