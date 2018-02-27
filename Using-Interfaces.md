In order for Slytherin to work, it's mandatory to implement a package to the following components below:

* [Container](https://github.com/rougin/slytherin/wiki/Container)
    * Resolves the dependencies of your class and stores it in a container for later use.
    * The package must be implemented in [PSR-11](https://github.com/php-fig/container) standard.
* [Routing](https://github.com/rougin/slytherin/wiki/Routing)
    * Dispatches defined routes to different handlers depending on rules that you have set up.
* [Http](https://github.com/rougin/slytherin/wiki/HTTP)
    * Provides a nice object-oriented interface for handling HTTP variables.
    * The package must be implemented in [PSR-7](https://github.com/php-fig/http-message) standard.

The following components below are not required to be implemented but might be useful:

* [Error Handler](https://github.com/rougin/slytherin/wiki/Error-Handler)
    * Detects and displays the error messages in a nice way.
* [Middleware](https://github.com/rougin/slytherin/wiki/Middleware)
    * Enables you to manipulate HTTP Request and HTTP Response objects with ease.
    * The package must be implemented in [PSR-7](https://github.com/php-fig/http-message) and [PSR-15](https://github.com/http-interop/http-middleware) standards.
* [Template](https://github.com/rougin/slytherin/wiki/Template)
    * Even PHP has already a built-in template engine, it is much easier to separate the concerns between the data and the template.

Including a package requires us to use an [interface](http://php.net/manual/en/language.oop5.interfaces.php). Interfaces are used as a bridge to interact with Slytherin.

## Example

[Whoops](http://filp.github.io/whoops) is an error handler package. To include it in the list of components, we must create a class and implement it to a [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/ErrorHandlerInterface.php) as provided by Slytherin. Or you can see an example of its implementation [here](https://github.com/rougin/slytherin/blob/master/src/Debug/WhoopsErrorHandler.php).

After that, set it in the `ErrorHandlerInterface` through ```Container```.

```php
use Rougin\Slytherin\Debug\ErrorHandlerInterface;
use Rougin\Slytherin\Debug\WhoopsErrorHandler;

$container = new Rougin\Slytherin\Container\Container;

$handler = new WhoopsErrorHandler(new Whoops\Run);

$container->set(ErrorHandlerInterface::class, $handler);
```