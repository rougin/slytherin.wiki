As Slytherin tries to be extensible as much as possible, there are many ways on how to setup the `Application` instance. One of them, which is the most important of the Slytherin package, is the `ContainerInterface` implementation:

``` php
// ...

// Add the above objects through a container ------------
$container = new Container;

$container->set(ServerRequestInterface::class, $request);

$container->set(ResponseInterface::class, $response);

$container->set(DispatcherInterface::class, $dispatcher);
// ------------------------------------------------------

// ...
```

The sample code highlighted above that can be found in the [[Basic Example|Basic-Example]] page is an example of a `ContainerInterface` implementation. In this implementation, the `$container` variable must be implemented in `Rougin\Slytherin\Container\ContainerInterface`:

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

Kindly notice that the said interface is extended to the `ContainerInterface` of the official PSR-11 package (`psr/container`) which is a common interface for dependency injection containers:

``` php
namespace Psr\Container;

/**
 * Describes the interface of a container that exposes methods to read its entries.
 */
interface ContainerInterface
{
    /**
     * Finds an entry of the container by its identifier and returns it.
     *
     * @param string $id Identifier of the entry to look for.
     *
     * @throws NotFoundExceptionInterface  No entry was found for **this** identifier.
     * @throws ContainerExceptionInterface Error while retrieving the entry.
     *
     * @return mixed Entry.
     */
    public function get(string $id);

    /**
     * Returns true if the container can return an entry for the given identifier.
     * Returns false otherwise.
     *
     * `has($id)` returning true does not mean that `get($id)` will not throw an exception.
     * It does however mean that `get($id)` will not throw a `NotFoundExceptionInterface`.
     *
     * @param string $id Identifier of the entry to look for.
     *
     * @return bool
     */
    public function has(string $id);
}
```

> [!TIP]
> Kindly read the [PSR-11 specification](https://www.php-fig.org/psr/psr-11/) to understand more of its concept and how to conform on its interfaces.

The `ContainerInterface` is regarded as the foundation of the Slytherin package since a container must be identified with its dependencies to resolve Slytherin's required core components (e.g., `HTTP`, `Middleware`, `Routing`, etc.).

## Third-party implementations

Slytherin also provides third-party implementations to the `ContainerInterface` for those who needs to use it right way and implement an improve version for the interface later. The said implementations can be found in the [[Container|Container]] page.

## Implementations under `ContainerInterface`

With the usage of `ContainerInterface`, it is possible to create alternative implementations to improve the maintainability and reusability of application code. One of its alternative implementation is the `Components` implementations which has its own [[implementation page|Components-Implementation]].