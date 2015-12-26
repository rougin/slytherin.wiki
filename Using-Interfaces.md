To make Slytherin working, we need to find the certain libraries or components that can be applied to the following categories below:

* [Container](https://github.com/rougin/slytherin/wiki/Container)
   * Resolves the dependencies of your class and makes sure that the correct objects are injected when the class is instantiated
* [Debugger](https://github.com/rougin/slytherin/wiki/Debugger)
   * Assists the user in the detection and correction of errors in the web application.
* [HTTP Components](https://github.com/rougin/slytherin/wiki/HTTP-Components)
   * Even though PHP has built-in variables in accessing HTTP, it is more easier if it has a nice object-oriented interface
* [Dispatcher](https://github.com/rougin/slytherin/wiki/Dispatcher)
   * Dispatches defined routes to different handlers depending on rules that you have set up

Including a component requires us to use an *interface*. Interfaces are used as a bridge for a component to actually interact with Slytherin.

## Example

[Whoops](http://filp.github.io/whoops/) is an error handler component. To include it in the list of components, we must create a class and implement it to a [Debugger Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/DebuggerInterface.php) as provided by Slytherin. Or you can see an example of its implementation [here](https://github.com/rougin/slytherin/blob/master/src/Debug/WhoopsDebugger.php).

After that, set it as a debugger component via ```Components```.

```php
$components = new Rougin\Slytherin\Components;

$components->setDebugger(
	new Rougin\Slytherin\Debug\WhoopsDebugger(new Whoops\Run)
);
```

The steps is also the same on other required components to be included. With the use of interfaces, this makes Slytherin extensible to other libraries or components that you want. More on about interfaces can be found [here](http://php.net/manual/en/language.oop5.interfaces.php). Also, more information about debuggers can be found [here](https://github.com/rougin/slytherin/wiki/Debugger).