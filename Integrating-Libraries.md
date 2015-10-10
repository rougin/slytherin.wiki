Integrating libraries in Slytherin is cool and simple, as long as you understand the usage of interfaces that is introduced [here](https://github.com/rougin/slytherin/wiki/Using-Interfaces).

Before we proceed on how to integrate libraries/components, it is important that you must have a dependency injector in order to resolve the dependencies of the library of your choice. It is also okay not to have it but you will having a hard time implementing a library to Slytherin without it.

## Example

Let's use [Twig](http://twig.sensiolabs.org/) as the template library and Slytherin's [Renderer Interface](https://github.com/rougin/slytherin/blob/master/src/Template/RendererInterface.php) for its interface. You can also view my implementation of it [here](https://github.com/rougin/slytherin/blob/master/src/Template/Twig.php).

You will now notice that the *Twig_Environment* is used as a dependency but according to their [documentation](http://twig.sensiolabs.org/doc/intro.html#installation), it is needed to be prepared first before it will be called as a dependency. In order to fix that, this is the time that we will use a dependency injector.

Let us now use [Auryn](https://github.com/rdlowrey/Auryn) and implement this library using the [Dependency Injector Interface](https://github.com/rougin/slytherin/blob/master/src/IoC/DependencyInjectorInterface.php). I have also provided a [built-in implementation](https://github.com/rougin/slytherin/blob/master/src/IoC/Auryn.php) for this.

Before adding it to the list of components for Slytherin to utilize, let's create a ```.php``` file where we will prepare the *Twig_Environment* as a dependency. 

```php
$injector = new Rougin\Slytherin\IoC\Auryn(new Auryn\Injector);

$injector->delegate('Twig_Environment', function () use ($injector) {
    $loader = new Twig_Loader_Filesystem('/your/folder/for/templates');
    $twig = new Twig_Environment($loader);

    return $twig;
});

return $injector;
```

After that, set it as a dependency injector component via ```ComponentCollection```.

```php
$components = new Rougin\Slytherin\ComponentCollection;

$components->setDependencyInjector($injector);
```

With that, you can now use Twig as a dependency to any class that you want include to it. More on information about dependency injector can be found [here](https://github.com/rougin/slytherin/wiki/Dependency-Injector).