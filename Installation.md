You can install ```Slytherin``` via [Composer](https://getcomposer.org):

``` bash
$ composer require rougin/slytherin --no-dev
```

## Usage

### Install specified interfaces

``` bash
$ composer require psr/container psr/http-message
```

### "Hello world" example

#### Using `\Rougin\Slytherin\Container\ContainerInterface`

``` php
// Define HTTP objects that is compliant to PSR-7 standards
$request  = new Rougin\Slytherin\Http\ServerRequest($_SERVER);
$response = new Rougin\Slytherin\Http\Response(http_response_code());

// Create routes from Rougin\Slytherin\Routing\RouterInterface...
$router = new Rougin\Slytherin\Routing\Router;

$router->get('/', [ 'App\Http\Controllers\WelcomeController', 'index' ]);

// ...then define it to Rougin\Slytherin\Routing\DispatcherInterface
$dispatcher = new Rougin\Slytherin\Routing\Dispatcher($router);

// Add the above objects through \Rougin\Slytherin\Container\ContainerInterface
$container = new Rougin\Slytherin\Container\Container;

$container->set('Psr\Http\Message\ServerRequestInterface', $request);
$container->set('Psr\Http\Message\ResponseInterface', $response);
$container->set('Rougin\Slytherin\Routing\DispatcherInterface', $dispatcher);

// Lastly, run the application using the definitions from the container
(new Rougin\Slytherin\Application($container))->run();
```

#### Using `Rougin\Integration\IntegrationInterface`

``` php
// Specify the integrations to be included and defined
$integrations = [];

$integrations[] = 'Rougin\Slytherin\Http\HttpIntegration';
$integrations[] = 'Rougin\Slytherin\Routing\RoutingIntegration';

// Create routes from Rougin\Slytherin\Routing\RouterInterface
$router = new Rougin\Slytherin\Routing\Router;

$router->get('/', [ 'App\Http\Controllers\WelcomeController', 'index' ]);

// Supply values to integrations through Rougin\Slytherin\Configuration
$config = (new Rougin\Slytherin\Integration\Configuration)
    ->set('app.http.server', $_SERVER)
    ->set('app.router', $router);

// Run the application using the specified integrations and configuration
(new Rougin\Slytherin\Application)->integrate($integrations, $config)->run();
```

### Run the application using PHP's built-in web server:

``` bash
$ php -S localhost:8000
```

Open your web browser and go to [http://localhost:8000](http://localhost:8000).

Regarding the example implementation above, you need to select a package of your choice and implement it with a provided interface in order for it to be integrated in Slytherin. More information about this can be found in the [Using Interfaces](https://github.com/rougin/slytherin/wiki/Using-Interfaces) section.

## Packages

Slytherin also provide implementations on each component (container, dispatcher, etc.) that are built on top of other existing packages. You will need to install their respective dependencies first before you can use it directly. You can look at these packages at the [```src```](https://github.com/rougin/slytherin/tree/master/src) directory.