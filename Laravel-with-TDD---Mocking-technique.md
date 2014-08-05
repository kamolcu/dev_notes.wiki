### How Laravel Framework help real unit test possible?
First of all, what does **real** unit test mean?

**Ans**: The real unit test means a testsuite that does not involve database, files, network, remote api calls or other external components to run the tests. The real unit test can run fast and run infinite repeatedly without side effect of running out of harddisk space, or too many connections created, or some kind of similar issue of resource decreasing during the test running.

Secondly, Laravel has [IoC](http://laravel.com/docs/ioc) container out-of-the-box. It provides a powerful mechanism to remove hard-coded class dependencies - dependency injection. Instead, the dependencies are injected at run-time, allowing for greater flexibility as dependency implementations may be swapped easily.

### Real life usage with PHPUnit Mock Object
You may create a file under app/start name **binded.php**
```php
// binded.php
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


