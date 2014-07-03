### Take a better look at expects()
1. Method details from package name PHPUnit_MockObject - MockObject.php:
``` php
interface PHPUnit_Framework_MockObject_MockObject
{
   /**
     * Registers a new expectation in the mock object and returns the match
     * object which can be infused with further details.
     *
     * @param  PHPUnit_Framework_MockObject_Matcher_Invocation       $matcher
     * @return PHPUnit_Framework_MockObject_Builder_InvocationMocker
     */
    public function expects(PHPUnit_Framework_MockObject_Matcher_Invocation $matcher);

    ...
    ...
}
```
1. **expects()** takes PHPUnit_Framework_MockObject_Matcher_Invocation as only argument.
2. Choices of what can be used as the expects() argument:
    * $this->once() - expects a method is executed exactly once.
    * $this->never() - expects a method never be called.
    * $this->any() - expects a method will be called at any amount of time (0 to n).
    * $this->atLeastOnce() - expects a method will be called at 1 to n time.
    * $this->at($index) - expects a method will be invoked at the given $index.
    * $this->exactly($count) - expects a method will be executed exactly as $count time specified.
    * $this->atMost($allowedInvocations) - expects a method will be executed not more than allowedInvocations times.

### Examples:
Most of the choices are straightforward to use:
```
$stub->expects($this->any())->...
$stub->expects($this->never())->...
$stub->expects($this->once())->...
$stub->expects($this->atLeastOnce())->...
$stub->expects($this->exactly(2))->...
$stub->expects($this->exactly(0))->... // Same result as never
$stub->expects($this->atMost(3))->...
```

### Advance use of at()

The example below expects a mock object to be called **read** at first and then **write** as second invokation.
```
$inputFile->expects($this->at(0))
           ->method('read')
           ->will($this->returnValue("3 4"));

$inputFile->expects($this->at(1))
           ->method('write')
           ->will($this->identicalTo(24));

```