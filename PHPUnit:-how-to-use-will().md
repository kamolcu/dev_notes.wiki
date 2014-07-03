Reference: class **PHPUnit_Framework_MockObject_Builder_InvocationMocker** implementation

There are many ways to use **will** as below:
* will(PHPUnit_Framework_MockObject_Stub $stub)
* willReturn($value)
* willReturnMap(array $valueMap)
* willReturnArgument($argumentIndex)
* willReturnCallback($callback)
* willReturnSelf()
* willReturnOnConsecutiveCalls(arg1, arg2, ...)
* willThrowException(Exception $exception)

### Real life example
```php
    // Configure the stub.
    $stub->expects($this->any())
         ->method('doSomething')
         ->will($this->returnValue('foo'));

    $mock->expects($this->any())
         ->method('doSomething')
         ->willReturn('something');

    // willReturnMap vs will($this->returnValueMap($map))
    $map = array(
               array('a', 'b', 'c', 'd'),
               array('e', 'f', 'g', 'h')
           );
    $mock = $this->getMock('AnInterface');
    $mock->expects($this->any())
         ->method('doSomething')
         ->will($this->returnValueMap($map));
    $mock->expects($this->any())
         ->method('doSomething')
         ->willReturnMap($map);

    // willReturnArgument vs will($this->returnArgument(1))
    $mock = $this->getMock('AnInterface');
    $mock->expects($this->any())
         ->method('doSomething')
         ->will($this->returnArgument(1));
    $this->assertEquals('b', $mock->doSomething('a', 'b'));

    $mock = $this->getMock('AnInterface');
    $mock->expects($this->any())
         ->method('doSomething')
         ->willReturnArgument(1);
    $this->assertEquals('b', $mock->doSomething('a', 'b'));

    // willReturnCallback vs will($this->returnCallback('functionCallback'))
    $mock = $this->getMock('SomeClass', array('doSomething'), array(), '', FALSE);
    $mock->expects($this->once())
         ->method('doSomething')
         ->will($this->returnCallback('functionCallback'));
    $this->assertEquals('pass', $mock->doSomething('foo', 'bar'));

    $mock = $this->getMock('SomeClass', array('doSomething'), array(), '', FALSE);
    $mock->expects($this->once())
         ->method('doSomething')
         ->willReturnCallback('functionCallback');
    $this->assertEquals('pass', $mock->doSomething('foo', 'bar'));

    // willReturnSelf vs will($this->returnSelf())
    $mock = $this->getMock('AnInterface');
    $mock->expects($this->any())
         ->method('doSomething')
         ->will($this->returnSelf());
    $this->assertEquals($mock, $mock->doSomething());

    $mock = $this->getMock('AnInterface');
    $mock->expects($this->any())
         ->method('doSomething')
         ->willReturnSelf();
    $this->assertEquals($mock, $mock->doSomething());

   // Return different value on different calls chain
    $mock = $this->getMock('AnInterface');
    $mock->expects($this->any())
         ->method('doSomething')
         ->willReturnOnConsecutiveCalls('a', 'b', 'c');
    $this->assertEquals('a', $mock->doSomething());
    $this->assertEquals('b', $mock->doSomething());
    $this->assertEquals('c', $mock->doSomething());

    // willThrowException
    $mock = $this->getMock('AnInterface');
    $mock->expects($this->any())
         ->method('doSomething')
         ->willThrowException(new Exception);
    try {
        $mock->doSomething();
    } catch (Exception $e) {
        return;
    }
    $this->fail();
```