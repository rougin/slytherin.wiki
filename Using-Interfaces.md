To make Slytherin working, we need to find the certain libraries or components that can be applied to the following categories below:

* [Dependency Injector](https://github.com/rougin/slytherin/wiki/Dependency-Injector)
   * Resolves the dependencies of your class and makes sure that the correct objects are injected when the class is instantiated
* [Error Handler](https://github.com/rougin/slytherin/wiki/Error-Handler)
   * Allows you to customize what happens if your code results in an error
* [HTTP Components](https://github.com/rougin/slytherin/wiki/HTTP-Components)
   * Even though PHP has built-in variables in accessing HTTP, it is more easier if it has a nice object-oriented interface
* [Router](https://github.com/rougin/slytherin/wiki/Router)
   * Dispatches to different handlers depending on rules that you have set up

Including a component requires us to use an *interface*. Interfaces are used as a bridge for a component to actually interact with Slytherin.

## Example

[Whoops](http://filp.github.io/whoops/) is an error handler library. To include it in the list of components, we must create a class and implement it to a [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/Interfaces/ErrorHandling/ErrorHandlerInterface.php) as provided by Slytherin.

```php
use Rougin\Slytherin\Interfaces\ErrorHandling\ErrorHandlerInterface;
use Whoops\Handler\PrettyPageHandler;
use Whoops\Run;

class Whoops implements ErrorHandlerInterface
{
    protected $environment;
    protected $whoops;

    public function __construct(Run $whoops)
    {
        $this->whoops = $whoops;
    }

    public function setEnvironment($environment)
    {
        $this->environment = $environment;
    }

    public function display()
    {
        if ($this->environment !== 'production') {
            $this->whoops->pushHandler(new PrettyPageHandler);
        } else {
            $this->whoops->pushHandler(function ($e) {
                echo 'Friendly error page and send an email to the developer';
            });
        }

        return $this->whoops->register();
    }
}
```

After that, include it in the list of components.

```php
use App\Components\Whoops;
use Whoops\Run;

return [
    'error_handler' => new Whoops(new Run)
];
```

The steps is also the same on other required components to be included. With the use of interfaces, this makes Slytherin extensible to other libraries or components that you want. More on about interfaces can be found [here](http://php.net/manual/en/language.oop5.interfaces.php). Also, more information about error handlers can be found [here](https://github.com/rougin/slytherin/wiki/Error-Handler).