As Slytherin tries to be extensible as much as possible, there are many ways on how to setup the `Application` instance:

## Using the `ContainerInterface` Implementation

The sample code found in the [[Basic Example|Basic-Example]] page is an example of a `ContainerInterface` implementation:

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

In this implementation, the `$container` variable must be implemented in `Rougin\Slytherin\Container\ContainerInterface`:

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
> Kindly read the [PSR-11 specification](https://www.php-fig.org/psr/psr-11/) to understand more of its concept.

The `ContainerInterface` is regarded as the bedrock of the Slytherin package since a container must be identified with its dependencies to resolve Slytherin's required core components (e.g., `HTTP`, `Middleware`, `Routing`, etc.).

### Third-party implementations

Slytherin also provides third-party implementations to the `ContainerInterface`. The said implementations can be found in the [[Container|Container]] page.

## Using the `Components` implementation

Prior to the concept of PSR-11, the `Components` class is used for handling Slytherin's core components. In the current version of Slytherin, the said class is also implemented to the `ContainerInterface`:

``` diff
 // app/web/index.php

-use Psr\Http\Message\ResponseInterface;
-use Psr\Http\Message\ServerRequestInterface;
 use Rougin\Slytherin\Application;
-use Rougin\Slytherin\Container\Container;
+use Rougin\Slytherin\Components;
 use Rougin\Slytherin\Http\Response;
 use Rougin\Slytherin\Http\ServerRequest;
 use Rougin\Slytherin\Routing\Dispatcher;
-use Rougin\Slytherin\Routing\DispatcherInterface;
 use Rougin\Slytherin\Routing\Router;

 require 'vendor/autoload.php';

+$components = new Components;
+
 // Define HTTP objects that is compliant to PSR-07 standards ---
 $request = new ServerRequest((array) $_SERVER);
+$components->setHttpRequest($request);

 $response = new Response(http_response_code());
+$components->setHttpResponse($response);
 // -------------------------------------------------------------

 // Create a new router to add an HTTP route... ---
@@ -31,18 +32,13 @@ $router->get('/', function ()

 // ...then define it to a dispatcher ---
 $dispatcher = new Dispatcher($router);
+
+$components->setDispatcher($dispatcher);
 // -------------------------------------

-// Add the above objects through a container ------------
-$container = new Container;
-
-$container->set(ServerRequestInterface::class, $request);
-
-$container->set(ResponseInterface::class, $response);
-
-$container->set(DispatcherInterface::class, $dispatcher);
-// ------------------------------------------------------

 // Lastly, run the application ------
-(new Application($container))->run();
+(new Application($components))->run();
 // ----------------------------------
```

> [!NOTE]
> The `Components` class is only another name for the `Collection` class. More information for this class can be found in its own [[Collection|Collection]] page.

## Using the `IntegrationInterface` implementation

This implementation is another way of organizing the application code and make it reusable. Its concept is similar to the `Components` class but their difference is that the `IntegrationInterface` is not being used exclusively for Slytherin's core components. With this, it is possible for defining the instances needed to an application first prior receiving the HTTP request.

### Basic Example

The example below is an implementation of the [`RoutingIntegration`](https://github.com/rougin/slytherin/blob/master/src/Routing/RoutingIntegration.php). This integration will create a class that is based on the [`DispatcherInterface`](https://github.com/rougin/slytherin/blob/master/src/Routing/DispatcherInterface.php) of the `Routing` component and will accept a [`RouterInterface`](https://github.com/rougin/slytherin/blob/master/src/Routing/RoutingInterface.php) from the configuration:

``` php
namespace Rougin\Slytherin\Routing;

use Rougin\Slytherin\Container\ContainerInterface;
use Rougin\Slytherin\Integration\Configuration;
use Rougin\Slytherin\Integration\IntegrationInterface;
use Rougin\Slytherin\System;

class RoutingIntegration implements IntegrationInterface
{
    // ...

    /**
     * Defines the specified integration.
     *
     * @param  \Rougin\Slytherin\Container\ContainerInterface $container
     * @param  \Rougin\Slytherin\Integration\Configuration    $config
     * @return \Rougin\Slytherin\Container\ContainerInterface
     */
    public function define(ContainerInterface $container, Configuration $config)
    {
        $dispatcher = new Dispatcher;

        $router = $config->get('app.router', new Router);

        if ($this->wants('fastroute'))
        {
            $dispatcher = new FastRouteDispatcher;
        }

        if ($this->wants('phroute'))
        {
            $dispatcher = new PhrouteDispatcher;
        }

        $container->set(System::DISPATCHER, $dispatcher);

        return $container->set(System::ROUTER, $router);
    }

    // ...
}
```