<!-- To make Slytherin working, we need to find the a package to be implemented  to the following components below: -->
In order for Slytherin to work, it's mandatory to implement a package to the following components below:

* [Container](https://github.com/rougin/slytherin/wiki/Container)
    * Resolves the dependencies of your class and stores it in a container for later use.
    * The package must be implemented in [Interop\ContainerInterface](https://github.com/container-interop/container-interop)
* [Dispatcher](https://github.com/rougin/slytherin/wiki/Dispatcher)
    * Dispatches defined routes to different handlers depending on rules that you have set up
* [HTTP](https://github.com/rougin/slytherin/wiki/HTTP)
    * Even though PHP has built-in variables in accessing HTTP, it is easier if it has a nice object-oriented interface
    * The package must be implemented in [Psr\Http\Message\ServerRequestInterface](https://github.com/php-fig/http-message/blob/master/src/ServerRequestInterface.php) and [Psr\Http\Message\ResponseInterface](https://github.com/php-fig/http-message/blob/master/src/ResponseInterface.php)

The following components below are not required to be implemented but might be useful to your application:

* [Debugger](https://github.com/rougin/slytherin/wiki/Debugger)
    * Assists the user in the detection and correction of errors in the web application.
* [Middleware](https://github.com/rougin/slytherin/wiki/Middleware)
    * Enables you to manipulate HTTP Request and HTTP Response objects
    * The package must support the interfaces [Psr\Http\Message\ServerRequestInterface](https://github.com/php-fig/http-message/blob/master/src/ServerRequestInterface.php) and [Psr\Http\Message\ResponseInterface](https://github.com/php-fig/http-message/blob/master/src/ResponseInterface.php)
* [Template](https://github.com/rougin/slytherin/wiki/Template)
    * PHP has already a built-in template engine, but it is much easier to seperate the concerns between the data and the template

Including a package requires us to use an *interface*. Interfaces are used as a bridge to interact with Slytherin.

## Example

[Whoops](http://filp.github.io/whoops/) is an error handler component. To include it in the list of components, we must create a class and implement it to a [Debugger Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/DebuggerInterface.php) as provided by Slytherin. Or you can see an example of its implementation [here](https://github.com/rougin/slytherin/blob/master/src/Debug/WhoopsDebugger.php).

After that, set it as a debugger component via ```Component\Collection```.

```php
$components = new Rougin\Slytherin\Component\Collection;

$components->setDebugger(
    new Rougin\Slytherin\Debug\Whoops\Debugger(new Whoops\Run)
);
```

The steps is also the same on other required packages to be included. With the use of interfaces, this makes Slytherin extensible to other packages that you want. More on about interfaces can be found [here](http://php.net/manual/en/language.oop5.interfaces.php) and for more information about debuggers, it can be found [here](https://github.com/rougin/slytherin/wiki/Debugger).