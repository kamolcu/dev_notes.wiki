### TestCase Class
Reference: _Laravel Framework version 4.1.28_
(Run command **php artisan --version**)
```PHP
<?php namespace Illuminate\Foundation\Testing;

use Illuminate\View\View;
use Illuminate\Auth\UserInterface;

abstract class TestCase extends \PHPUnit_Framework_TestCase {
...

protected function refreshApplication()
...
// Call the given URI and return the Response.
public function call()
...
// Call the given HTTPS URI and return the Response.
public function callSecure()
...
// Call a controller action and return the Response.
public function action($method, $action, $wildcards = array(), 
$parameters = array(), $files = array(), $server = array(), $content = null, $changeHistory = true)
...
// Call a named route and return the Response.
public function route($method, $name, $routeParameters = array(), 
$parameters = array(), $files = array(), $server = array(), $content = null, $changeHistory = true)
...
// Assert that the client response has an OK status code.
public function assertResponseOk()
...
// Assert that the client response has a given code.
public function assertResponseStatus($code)
...
// Assert that the response view has a given piece of bound data.
public function assertViewHas($key, $value = null)
...
// Assert that the view has a given list of bound data.
public function assertViewHasAll(array $bindings)
...
// Assert that the response view is missing a piece of bound data.
public function assertViewMissing($key)
...
// Assert whether the client was redirected to a given URI.
public function assertRedirectedTo($uri, $with = array())
...
// Assert whether the client was redirected to a given route.
public function assertRedirectedToRoute($name, $parameters = array(), $with = array())
...
// Assert whether the client was redirected to a given action.
public function assertRedirectedToAction($name, $parameters = array(), $with = array())
...
// Assert that the session has a given list of values.
public function assertSessionHas($key, $value = null)
...
```