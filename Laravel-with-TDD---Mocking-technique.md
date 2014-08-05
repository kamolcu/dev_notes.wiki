### How Laravel Framework help real unit test possible?
First of all, what does **real** unit test mean?

**Ans**: The real unit test means a testsuite that does not involve database, files, network, remote api calls or other external components to run the tests. The real unit test can run fast and run infinite repeatedly without side effect of running out of harddisk space, or too many connections created, or some kind of similar issue of resource decreasing during the test running.

Secondly, Laravel has [IoC](http://laravel.com/docs/ioc) container out-of-the-box. It provides a powerful mechanism to remove hard-coded class dependencies - dependency injection. Instead, the dependencies are injected at run-time, allowing for greater flexibility as dependency implementations may be swapped easily.

### Real life usage with PHPUnit Mock Object
You may create a file under app/start name **binded.php**
```php
// app/start/binded.php
App::bind('YourClassInterface', 'YourRealClass');
```
Link binded.php file to be known globally by adding `require __DIR__.'/binded.php';` at the end of app/start/global.php
```php
// app/start/global.php
...
...
require app_path().'/filters.php';

// Add binded.php linking here
require __DIR__.'/binded.php';
```

In unit test code, use App::singleton() to dynamically bind mock object before the target object will be called. Using App::singleton() ensures that the mock object will be used. In some cases, App::bind() does not work.
```php
// app/tests/YourTestClass.php

public function testMyClass(){
    // -- The code below will give a mock object that return 
    // $mockResult to caller when the 'myTestMethod' is called
    $mockResult = array('fake result');
    App::singleton('YourClassInterface', function($mockResult)
        $mock = $this->getMockBuilder('YourRealClass')
                ->setMethods(array('myTestMethod'))
                ->getMock();
        // Set expectation
        $mock->expects($this->once())
             ->method('myTestMethod')
             ->will($this->returnValue($mockResult));
        return $mock;
    );
    // -- end of create a mock object code

    // Star test code
    // (See ClassWrapper implementation next)
    $aClassWrapper = new ClassWrapper();
    $actual = $aClassWrapper->callMyTestMethod(); 
    $this->assertEquals($mockResult, $actual);
}
```
In ClassWrapper class must implement something like this:
```php
class ClassWrapper{
    public function callMyTestMethod(){
        // Dependency injection can be done
        // via App::make()
        $obj = App::make('YourClassInterface');
        return $obj->myTestMethod();
    }
}
```