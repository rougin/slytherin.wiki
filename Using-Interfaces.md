To make Slytherin working, we need to find the certain libraries or components that can be applied to the following categories below:

* [Dependency Injector](https://github.com/rougin/slytherin/wiki/Dependency-Injector)
   * Resolves the dependencies of your class and makes sure that the correct objects are injected when the class is instantiated
* [Error Handler](https://github.com/rougin/slytherin/wiki/Error-Handler)
   * Allows you to customize what happens if your code results in an error
* [HTTP Components](https://github.com/rougin/slytherin/wiki/HTTP-Components)
   * Even though PHP has built-in variables in accessing HTTP, it is more easier if it has a nice object-oriented interface
* [Dispatcher](https://github.com/rougin/slytherin/wiki/Dispatcher)
   * Dispatches defined routes to different handlers depending on rules that you have set up

Including a component requires us to use an *interface*. Interfaces are used as a bridge for a component to actually interact with Slytherin.

## Example

[Whoops](http://filp.github.io/whoops/) is an error handler library. To include it in the list of components, we must create a class and implement it to a [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/ErrorHandler/ErrorHandlerInterface.php) as provided by Slytherin. Or you can see an example of its implementation [here](https://github.com/rougin/slytherin/blob/master/src/ErrorHandler/Whoops.php).

After that, set it as an error handler component via ```ComponentCollection```.

```php
$components = new Rougin\Slytherin\ComponentCollection;

$components->setErrorHandler(new Rougin\Slytherin\ErrorHandler\Whoops(new Whoops\Run));
```

The steps is also the same on other required components to be included. With the use of interfaces, this makes Slytherin extensible to other libraries or components that you want. More on about interfaces can be found [here](http://php.net/manual/en/language.oop5.interfaces.php). Also, more information about error handlers can be found [here](https://github.com/rougin/slytherin/wiki/Error-Handler).