In Slytherin, [object interfaces](https://www.php.net/manual/en/language.oop5.interfaces.php) are used to integrate its defined components. Below are the available components of Slytherin with their respective interface names:

## Container

- The most important component in the Slytherin core as it is responsible for preparing its dependencies.
- Containers store the instances and dependencies of an application for later use.
- The package must be implemented in `Rougin\Slytherin\Container\ContainerInterface`

``` php
namespace Rougin\Slytherin\Container;

use Psr\Container\ContainerInterface as PsrContainerInterface;

/**
 * Container Interface
 *
 * An interface for handling PSR-11 containers.
 *
 * @package Slytherin
 * @author  Rougin Gutib <rougingutib@gmail.com>
 */
interface ContainerInterface extends PsrContainerInterface
{
    /**
     * Sets a new instance to the container.
     *
     * @param  string $id
     * @param  mixed  $concrete
     * @return self
     */
    public function set($id, $concrete);
}
```

> [!NOTE]
> The said `ContainerInterface` is an extended implementation of the [PSR-11](https://github.com/php-fig/container) standard (`psr/container`).

- More information can be found in its [Container](https://github.com/rougin/slytherin/wiki/Container) page.

## Routing

- One of the required components of Slytherin that dispatches defined routes to different handlers depending on rules that you have set up.
- To implement a custom `Routing` component, it must be implemented in `Rougin\Slytherin\Routing\DispatcherInterface`:

``` php
namespace Rougin\Slytherin\Routing;

/**
 * Dispatcher Interface
 *
 * An interface for handling third-party route dispatchers.
 *
 * @package Slytherin
 * @author  Rougin Gutib <rougingutib@gmail.com>
 */
interface DispatcherInterface
{
    /**
     * Dispatches against the provided HTTP method verb and URI.
     *
     * @param  string $method
     * @param  string $uri
     * @return \Rougin\Slytherin\Routing\RouteInterface
     *
     * @throws \BadMethodCallException
     */
    public function dispatch($method, $uri);

    /**
     * Sets the router and parse its available routes if needed.
     *
     * @param  \Rougin\Slytherin\Routing\RouterInterface $router
     * @return self
     *
     * @throws \UnexpectedValueException
     */
    public function setRouter(RouterInterface $router);
}
```

- More information can be found in its [Routing](https://github.com/rougin/slytherin/wiki/Routing) page.

## HTTP

- A required component for Slytherin that should provide a nice object-oriented interface for handling HTTP variables.
- To integrate a custom HTTP component to Slytherin, must be implemented in a [PSR-07](https://github.com/php-fig/http-message) standard (`psr/http-message`).
- More information for this component can be found in its [[HTTP|HTTP]] page.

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