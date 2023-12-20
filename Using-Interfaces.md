In Slytherin, [object interfaces](https://www.php.net/manual/en/language.oop5.interfaces.php) are used to integrate its defined components. Below are the available components of Slytherin with their respective interface names:

## Container

- The most important component in the Slytherin core as it is responsible for preparing its dependencies.
- Containers store the instances and dependencies of an application for later use.
- The package must be implemented in `Rougin\Slytherin\Container\ContainerInterface`, which is an extended implementation of the [PSR-11 (https://github.com/php-fig/container) standard
- More information can be found in its [Container](https://github.com/rougin/slytherin/wiki/Container) page.

* [Routing](https://github.com/rougin/slytherin/wiki/Routing)
    * Dispatches defined routes to different handlers depending on rules that you have set up
    * Package must be implemented in a [DispatcherInterface](https://github.com/rougin/slytherin/blob/master/src/Routing/DispatcherInterface.php)
* [Http](https://github.com/rougin/slytherin/wiki/HTTP)
    * Provides a nice object-oriented interface for handling HTTP variables
    * Package must be implemented in a [PSR-7](https://github.com/php-fig/http-message) standard

The following items below are not required but might be useful in the application development:

* [Error Handler](https://github.com/rougin/slytherin/wiki/Error-Handler)
    * Detects and displays the error messages in a nice way
    * Package must be implemented in an [ErrorHandlerInterface](https://github.com/rougin/slytherin/blob/master/src/Debug/ErrorHandlerInterface.php)
* [Middleware](https://github.com/rougin/slytherin/wiki/Middleware)
    * Enables you to manipulate HTTP Request and HTTP Response objects with ease
    * Package must be implemented in [PSR-7](https://github.com/php-fig/http-message) and [PSR-15](https://github.com/http-interop/http-middleware) standards
* [Template](https://github.com/rougin/slytherin/wiki/Template)
    * Even PHP has already a built-in template engine, it is much easier to separate the concerns between the data and the template
    * Package must be implemented in a [RendererInterface](https://github.com/rougin/slytherin/blob/master/src/Template/RendererInterface.php)

Including a package requires to use an [interface](http://php.net/manual/en/language.oop5.interfaces.php) to interact to the framework.

## Example

[Whoops](http://filp.github.io/whoops) is an error handler package. To integrate it to Slytherin, create a class and implement it to an [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/ErrorHandlerInterface.php). An example of this implementation can be found [here](https://github.com/rougin/slytherin/blob/master/src/Debug/WhoopsErrorHandler.php).

```php
use Rougin\Slytherin\Debug\ErrorHandlerInterface;
use Rougin\Slytherin\Debug\WhoopsErrorHandler;

$container = new Rougin\Slytherin\Container\Container;

$whoops = new WhoopsErrorHandler(new Whoops\Run);

$container->set(ErrorHandlerInterface::class, $whoops);
```