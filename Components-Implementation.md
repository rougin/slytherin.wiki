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

## Usage of `Collection` class

The `Components` class is only another name for the `Collection` class. More information for this class can be found in its own [[Collection|Collection]] page.

## Implementation of `IntegrationInterface`

As the previously discussed implementation is created prior to the `ContainerInterface`, there is another way for abstracting application code which is the `IntegrationInterface` implementation. A guide for the said implementation can be found in its [["IntegrationInterface" Implementation|IntegrationInterface-Implementation]] page.