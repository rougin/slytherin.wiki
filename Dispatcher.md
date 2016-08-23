A ```Dispatcher``` uses the information from the ```Router``` to actually generate the resource. If the ```Router``` is asking for directions then the dispatcher is the actual process of following those directions. the dispatcher knows exactly what to create and the steps needed to generate the resource, but only after getting the directions from the ```Router``` (see [here](http://stackoverflow.com/questions/11700603/what-is-the-difference-between-url-router-and-dispatcher)). Basically, without the ```Router```, the ```Dispatcher``` would not know what are the available routes that can be generated from.

## Example

To integrate a dispatcher to Slytherin, you will need to implement the component both in [Dispatcher Interface](https://github.com/rougin/slytherin/blob/master/src/Dispatching/DispatcherInterface.php) and [Router Interface](https://github.com/rougin/slytherin/blob/master/src/Dispatching/RouterInterface.php). I have also provided a sample implementation of a Dispatcher and Router [here](https://github.com/rougin/slytherin/tree/master/src/Dispatching/Vanilla).

Before adding it as a dispatcher component via ```Component\Collection```, you may need to get first the routes for the dispatcher to utilize.

```php
$components = new Rougin\Slytherin\Component\Collection;

$router = $container->add('Rougin\Slytherin\Dispatching\Vanilla\Router');

$router->addRouter('GET', '/greet', [ 'App\GreetController', 'show' ]);

$components->setDispatcher(
    $container->add('Rougin\Slytherin\Dispatching\Vanilla\Dispatcher')
);
```

**NOTE**: If you implemented a container before this, you can also do like the example above. It can saves your time from setting up the parameters for the component.