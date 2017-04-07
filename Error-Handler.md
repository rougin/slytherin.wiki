An error handler assists you in the detection and correction of errors in your applications.

Errors are a good way to display what is wrong in your application, from a developer's perspective. But it can be very dangerous to show a very detailed error message into production because it might get used as a information by hackers on how to gain access to your precious application. To fix that kind of problem, you must disable error handling in PHP in a production environment.

## Example

To integrate an error handler to Slytherin, you will need to implement the component in an [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/ErrorHandlerInterface.php). Let us use [Whoops](http://filp.github.io/whoops) in this example but it is up to you on what package you will use. The example of this implementation can be found [here](https://github.com/rougin/slytherin/blob/master/src/Debug/WhoopsErrorHandler.php).

```php
$container = new Rougin\Slytherin\Container\Container;

$handler = new Rougin\Slytherin\Debug\WhoopsErrorHandler(new Whoops\Run);

$container->set('Rougin\Slytherin\Debug\ErrorHandlerInterface', $handler);
```