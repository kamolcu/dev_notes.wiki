### Take a better look at expects()
1. **expects()** takes PHPUnit_Framework_MockObject_Matcher_Invocation as only argument.
2. Choices of what can be used as the expects() argument:
    * $this->once() - expects a method is executed exactly once.
    * $this->never() - expects a method never be called.
    * $this->any() - expects a method will be called at any amount of time (0 to n).
    * $this->atLeastOnce() - expects a method will be called at 1 to n time.
    * $this->at($index) - expects a method will be invoked at the given $index.
    * $this->exactly($count) - expects a method will be executed exactly as $count time specified.

Examples:
Most of the choices are straightforward to use:
```
$stub->expects($this->any())->...


```