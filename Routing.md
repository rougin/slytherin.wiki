Routing is one of the required components of Slytherin that stores HTTP routes (through `RouterInterface`) and matches the result from the given HTTP method and URI through a dispatcher (`DispatcherInterface`). The difference between a router and a dispatcher is explained carefully in this [post](http://stackoverflow.com/questions/11700603/what-is-the-difference-between-url-router-and-dispatcher).

## Example Code

Below code shows an example how the storing HTTP routes and dispatching them works:

``` php
namespace Rougin\Sample;

class Hello
{
    public function greet()
    {
        return 'Hello world!';
    }
}
```

``` php
// app/web/index.php

use Rougin\Slytherin\Routing\Dispatcher;
use Rougin\Slytherin\Routing\Router;

$router = new Router;

$router->get('/', 'Rougin\Sample\Hello@greet');

$dispatch = new Dispatcher($router);

$method = $_SERVER['REQUEST_METHOD'];
$uri = $_SERVER['REQUEST_URI'];

/** @var \Rougin\Slytherin\Routing\RouteInterface */
$route = $dispatch->dispatch($method, $uri);
```

The `dispatch` method should return a `RouteInterface` that contains the route details. If there is no route found against the specified `$method` and `$uri`, a `BadMethodCallException` should be thrown.

## Using `RoutingIntegration`

A `RoutingIntegration` can be used to reduce the time of instantiating HTTP routes to an application. The example implementation of the said component integration can be found in the [["IntegrationInterface" Implementation|IntegrationInterface-Implementation]] page:

``` php
// app/web/index.php

// ...

use Rougin\Slytherin\Configuration;
use Rougin\Slytherin\Routing\Router;
use Rougin\Slytherin\Routing\RoutingIntegration;

// ...

$config = new Configuration;

// ...

// Create a new router to add an HTTP route... ---
$router = new Router;

$router->get('/', function ()
{
    return 'Hello world!';
});

$config->set('app.router', $router);
// -----------------------------------------------

// ...then define it to a dispatcher ---
$items = array(new RoutingIntegration);
// -------------------------------------

// ...
```