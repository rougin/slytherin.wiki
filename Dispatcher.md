A Dispatcher uses the information from the ```Router``` to actually generate the resource. If the ```Router``` is asking for directions then the dispatcher is the actual process of following those directions. the dispatcher knows exactly what to create and the steps needed to generate the resource, but only after getting the directions from the ```Router``` (see [here](http://stackoverflow.com/questions/11700603/what-is-the-difference-between-url-router-and-dispatcher)). Basically, without the ```Router```, the ```Dispatcher``` would not know what are the available routes that can be generated from.

## Example

To integrate a dependency injector to Slytherin, you will need to implement the component both in [Dispatcher Interface](https://github.com/rougin/slytherin/blob/master/src/Dispatching/DispatcherInterface.php) and [Router Interface](https://github.com/rougin/slytherin/blob/master/src/Dispatching/RouterInterface.php). Let's use [FastRoute](https://github.com/nikic/FastRoute) in this example but it's up to you on what component you will choose and how you will implement the component.

```php
use FastRoute\RouteCollector;
use Rougin\Slytherin\Dispatching\RouterInterface;

/**
 * Router
 *
 * A simple router that is built on top of FastRoute.
 *
 * https://github.com/nikic/FastRoute
 * 
 * @package Slytherin
 * @author  Rougin Royce Gutib <rougingutib@gmail.com>
 */
class Router implements RouterInterface
{
    protected $routes;

    public function __construct(array $routes = array())
    {
        $this->routes = $routes;
    }

    public function addRoute($httpMethod, $route, $handler)
    {
        array_push($this->routes, [$httpMethod, $route, $handler]);

        return $this;
    }

    public function getRoutes()
    {
        return function (RouteCollector $routeCollector) {
            foreach ($this->routes as $route) {
                $routeCollector->addRoute($route[0], $route[1], $route[2]);
            }
        };
    }
}
```

```php
use Closure;
use Rougin\Slytherin\Http\ResponseInterface;
use FastRoute\Dispatcher as FastRouteDispatcher;
use Rougin\Slytherin\Dispatching\RouterInterface;
use Rougin\Slytherin\Dispatching\DispatcherInterface;

/**
 * Dispatcher
 *
 * A simple dispatcher that is built on top of FastRoute.
 *
 * https://github.com/nikic/FastRoute
 * 
 * @package Slytherin
 * @author  Rougin Royce Gutib <rougingutib@gmail.com>
 */
class Dispatcher implements DispatcherInterface
{
    protected $dispatcher;
    protected $response;
    protected $router;

    public function __construct(
        RouterInterface $router,
        ResponseInterface $response
    )
    {
        $this->router = $router;
        $this->response = $response;

        $this->dispatcher = \FastRoute\simpleDispatcher($router->getRoutes());
    }

    public function dispatch($httpMethod, $uri)
    {
        $className = '';
        $method = '';
        $parameters = [];

        $routeInfo = $this->dispatcher->dispatch($httpMethod, $uri);

        switch ($routeInfo[0]) {
            case FastRouteDispatcher::NOT_FOUND:
                $this->response->setContent('404 - Page not found');
                $this->response->setStatusCode(404);

                return $this->response->getContent();
            case FastRouteDispatcher::METHOD_NOT_ALLOWED:
                $this->response->setContent('405 - Method not allowed');
                $this->response->setStatusCode(405);

                return $this->response->getContent();
            case FastRouteDispatcher::FOUND:
                $isClosure = $routeInfo[1] instanceof Closure;

                if (is_object($routeInfo[1]) && $isClosure) {
                    $handler = $routeInfo[1];
                    $parameters = $routeInfo[2];

                    return call_user_func($handler, $parameters);
                }

                $className = $routeInfo[1][0];
                $method = $routeInfo[1][1];
                $parameters = $routeInfo[2];
        }

        return [$className, $method, $parameters];
    }
}
```

Before adding it as a dispatcher component via ```ComponentCollection```, you may need to get first the routes for the dispatcher to utilize.

```php
$components = new Rougin\Slytherin\ComponentCollection;

$router = $injector->make('Rougin\Slytherin\Dispatching\Router');

$router->addRouter('GET', '/greet', ['App\GreetController', 'show']);

$components->setDispatcher(
    $injector->make('Rougin\Slytherin\Dispatching\Dispatcher')
);
```

**NOTE**: If you included a dependency injector as a component, you can also do like the example above. It can saves your time from setting parameters for the component.