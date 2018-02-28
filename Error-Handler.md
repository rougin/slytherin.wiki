An error handler assists a developer in the detection and correction of errors in applications.

Errors are a good way to display what is wrong in an application, from a developer's perspective. But it can be very dangerous to show a very detailed error message into production because it might get used as a information by hackers on how to gain access to the application. With this vulnerability, error handling must be disabled in a production environment.

## Example

[Whoops](http://filp.github.io/whoops) is an error handler package. To integrate it to Slytherin, create a class and implement it to an [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/ErrorHandlerInterface.php). An example of this implementation can be found [here](https://github.com/rougin/slytherin/blob/master/src/Debug/WhoopsErrorHandler.php).

```php
use Rougin\Slytherin\Debug\ErrorHandlerInterface;
use Rougin\Slytherin\Debug\WhoopsErrorHandler;

$container = new Rougin\Slytherin\Container\Container;

$whoops = new WhoopsErrorHandler(new Whoops\Run);

$container->set(ErrorHandlerInterface::class, $whoops);
```