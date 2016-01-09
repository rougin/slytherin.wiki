You can install ```Slytherin``` via [Composer](https://getcomposer.org):

``` bash
$ composer require rougin/slytherin --no-dev
```

**Warning**: If you install Slytherin with dev dependencies, you will get packages that you may not use for your next web application (e.g., [Auryn](https://github.com/rdlowrey/auryn), [Diactoros](https://github.com/zendframework/zend-diactoros), etc.). These packages are required for testing only. They are not included when you run Composer with `--no-dev`.

## Usage

``` php
$components = new Rougin\Slytherin\ComponentCollection;

$components
    ->setDependencyInjector(/* Your favorite dependency injector */)
    ->setDispatcher(/* Your favorite dispatcher/router */)
    ->setErrorHandler(/* Your favorite error handler */)
    ->setHttp(
    	/* Your favorite request handler */,
    	/* Your favorite response handler */
    );

$application = new Rougin\Slytherin\Application($components);

$application->run();
```

Regarding the example implementation above, you need to select a package of your choice and implement it with a provided interface in order for it to be integrated in Slytherin. More information about this can be found in the [Using Interfaces](https://github.com/rougin/slytherin/wiki/Using-Interfaces) section.

## Libraries

Slytherin also provide implementations on each component (container, dispatcher, etc.) that are built on top of other existing libraries. You will need to install their respective dependencies first before you can use it directly. You can look at those libraries at the [```src```](https://github.com/rougin/slytherin/tree/master/src) directory. Also, there is no available sample implementation for the HTTP component. You just need to find a package that is a [PSR-7](http://www.php-fig.org/psr/psr-7/) compliant.