Integrating libraries in Slytherin is cool and simple, as long as you understand the usage of interfaces that is introduced [here](https://github.com/rougin/slytherin/wiki/Using-Interfaces).

Before we proceed on how to integrate libraries/components, it is important that you must have a [container](https://en.wikipedia.org/wiki/Container_(abstract_data_type)) in order to resolve the dependencies of the library of your choice. It is also okay not to have it but you will having a hard time implementing a library to Slytherin without it.

## Example

Let's use [Twig](http://twig.sensiolabs.org/) as the template library and Slytherin's [Renderer Interface](https://github.com/rougin/slytherin/blob/master/src/Template/RendererInterface.php) for its interface. You can see my implementation of this library [here](https://github.com/rougin/slytherin/blob/master/src/Template/Twig.php).

You will now notice that the ```Twig_Environment``` is used as a dependency but according to their [documentation](http://twig.sensiolabs.org/doc/intro.html#installation), it is needed to be prepared first before it will be called as a dependency. In order to fix that, this is the time that we will use a container.

You can now select a container library of your choice and it must be implemented in a [Container Interface](https://github.com/rougin/slytherin/blob/master/src/IoC/ContainerInterface.php). I have also provided a [built-in implementation](https://github.com/rougin/slytherin/blob/master/src/IoC/Container.php) for this.

Before adding it to the list of components for Slytherin to utilize, let us prepare the ```Twig_Environment``` as a dependency. 

```php
$container = new Rougin\Slytherin\IoC\Vanilla\Container;

$container->add('Twig_Environment', function () {
    $loader = new Twig_Loader_Filesystem('/your/folder/for/templates');
    $twig = new Twig_Environment($loader);

    return $twig;
});
```

After that, set it as a container component via ```Component\Collection```.

```php
$components = new Rougin\Slytherin\Component\Collection;

$components->setContainer($container);
```

With that, you can now use Twig as a dependency to any class that you want include to it. More on information about containers can be found [here](https://github.com/rougin/slytherin/wiki/Container).