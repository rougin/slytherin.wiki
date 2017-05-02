The [Routing](https://github.com/rougin/slytherin/tree/master/src/Routing) component consists of a [Dispatcher](https://github.com/rougin/slytherin/tree/master/src/Routing/Dispatcher.php) and a [Router](https://github.com/rougin/slytherin/tree/master/src/Routing/Router.php).

[What is the difference between a Router and Dispatcher?](http://stackoverflow.com/questions/11700603/what-is-the-difference-between-url-router-and-dispatcher)

> A ```Dispatcher``` uses the information from the ```Router``` to actually generate the resource. If the ```Router``` is asking for directions then the dispatcher is the actual process of following those directions. the dispatcher knows exactly what to create and the steps needed to generate the resource, but only after getting the directions from the ```Router```. Basically, without the ```Router```, the ```Dispatcher``` would not know what are the available routes that can be generated from.

## Example

To integrate a route dispatcher to Slytherin, you will need to implement the component both in [DispatcherInterface](https://github.com/rougin/slytherin/blob/master/src/Dispatching/DispatcherInterface.php) and [RouterInterface](https://github.com/rougin/slytherin/blob/master/src/Dispatching/RouterInterface.php) of the Routing component. I have also provided a sample implementation of both [Dispatcher](https://github.com/rougin/slytherin/tree/master/src/Routing/Dispatcher.php) and [Router](https://github.com/rougin/slytherin/tree/master/src/Routing/Router.php).

```php
$container = new Rougin\Slytherin\Container\Container;

// Create routes from Rougin\Slytherin\Routing\RouterInterface...
$router = new Rougin\Slytherin\Routing\Router;

$router->get('/', 'App\Http\Controllers\WelcomeController@index');

// ...then define it to Rougin\Slytherin\Routing\DispatcherInterface
$dispatcher = new Rougin\Slytherin\Routing\Dispatcher($router);

$container->set('Rougin\Slytherin\Routing\DispatcherInterface', $dispatcher);
```