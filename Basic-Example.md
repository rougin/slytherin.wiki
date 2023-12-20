## Installation

The Slytherin package can be installed through [Composer](https://getcomposer.org/):

``` bash
$ composer require rougin/slytherin
```

## Example Code

Below is an example code for creating a simple Slytherin-based application. Note that the implementation below is not official as it can be changed depending on the use cases of a project:

``` php
// app/web/index.php

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Rougin\Slytherin\Application;
use Rougin\Slytherin\Container\Container;
use Rougin\Slytherin\Http\Response;
use Rougin\Slytherin\Http\ServerRequest;
use Rougin\Slytherin\Routing\Dispatcher;
use Rougin\Slytherin\Routing\DispatcherInterface;
use Rougin\Slytherin\Routing\Router;

require 'vendor/autoload.php';

// Define HTTP objects that is compliant to PSR-07 standards ---
$request = new ServerRequest((array) $_SERVER);

$response = new Response(http_response_code());
// -------------------------------------------------------------

// Create a new router to add an HTTP route... ---
$router = new Router;

$router->get('/', function ()
{
    return 'Hello world!';
});
// -----------------------------------------------

// ...then define it to a dispatcher ---
$dispatcher = new Dispatcher($router);
// -------------------------------------

// Add the above objects through a container ------------
$container = new Container;

$container->set(ServerRequestInterface::class, $request);

$container->set(ResponseInterface::class, $response);

$container->set(DispatcherInterface::class, $dispatcher);
// ------------------------------------------------------

// Lastly, run the application ------
(new Application($container))->run();
// ----------------------------------
```

To run the above-written code, use the PHP's built-in web server:

``` bash
$ php -S localhost:8000 -t app/web
```

After running the server, open a web browser and access to [http://localhost:8000](http://localhost:8000). It should show a `Hello world!` text in the said web browser.

## Various Implementations

The above-mentioned example might be overwhelming at first, or it might not be in its best structure. However, one of the goals of Slytherin is not to be confined in a current structure be improve its code maintainability and reusability. These concepts will be explained and can be improved in the [[Implementations|ContainerInterface-Implementation]] page.