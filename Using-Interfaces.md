In order for Slytherin to work, it's mandatory to implement a package to the following components below:

* [Container](https://github.com/rougin/slytherin/wiki/Container)
    * Stores the instances and dependences of the application in a container for later use.
    * The package must be implemented in a [PSR-11](https://github.com/php-fig/container) standard.
* [Routing](https://github.com/rougin/slytherin/wiki/Routing)
    * Dispatches defined routes to different handlers depending on rules that you have set up.
    * The package must be implemented in a [DispatcherInterface](https://github.com/rougin/slytherin/blob/master/src/Routing/DispatcherInterface.php).
* [Http](https://github.com/rougin/slytherin/wiki/HTTP)
    * Provides a nice object-oriented interface for handling HTTP variables.
    * The package must be implemented in a [PSR-7](https://github.com/php-fig/http-message) standard.

The following components below are not required to be implemented but might be useful in the application development:

* [Error Handler](https://github.com/rougin/slytherin/wiki/Error-Handler)
    * Detects and displays the error messages in a nice way.
    * The package must be implemented in a [ErrorHandlerInterface](https://github.com/rougin/slytherin/blob/master/src/Debug/ErrorHandlerInterface.php).
* [Middleware](https://github.com/rougin/slytherin/wiki/Middleware)
    * Enables you to manipulate HTTP Request and HTTP Response objects with ease.
    * The package must be implemented in [PSR-7](https://github.com/php-fig/http-message) and [PSR-15](https://github.com/http-interop/http-middleware) standards.
* [Template](https://github.com/rougin/slytherin/wiki/Template)
    * Even PHP has already a built-in template engine, it is much easier to separate the concerns between the data and the template.
    * The package must be implemented in a [RendererInterface](https://github.com/rougin/slytherin/blob/master/src/Template/RendererInterface.php).

Including a package requires to use an [interface](http://php.net/manual/en/language.oop5.interfaces.php). Interfaces are used as a bridge to interact with Slytherin.

## Example

[Whoops](http://filp.github.io/whoops) is an error handler package. To include it in the list of components, create a class and implement it to an [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/ErrorHandlerInterface.php) as provided by Slytherin. An example of implementation of the said package can be found [here](https://github.com/rougin/slytherin/blob/master/src/Debug/WhoopsErrorHandler.php).

```php
use Rougin\Slytherin\Debug\ErrorHandlerInterface;
use Rougin\Slytherin\Debug\WhoopsErrorHandler;

$container = new Rougin\Slytherin\Container\Container;

$whoops = new WhoopsErrorHandler(new Whoops\Run);

$container->set(ErrorHandlerInterface::class, $whoops);
```