Integrating packages in Slytherin is simple, as long as you understand the usage of interfaces that is introduced [here](https://github.com/rougin/slytherin/wiki/Using-Interfaces).

Before we proceed on how to integrate packages, it is important that you must have a [PSR-11 compliant container](https://github.com/php-fig/container) in order to resolve the dependencies of the library of your choice. The container will be used by Slytherin to check and return the defined and available packages.

## Example

Let's use [Twig](http://twig.sensiolabs.org) as the template library and Slytherin's [Renderer Interface](https://github.com/rougin/slytherin/blob/master/src/Template/RendererInterface.php) for its interface. You can also see my implementation of this library [here](https://github.com/rougin/slytherin/blob/master/src/Template/TwigRenderer.php).

You will now notice that the ```Twig_Environment``` is used as a dependency but according to their [documentation](http://twig.sensiolabs.org/doc/intro.html#installation), it is needed to be prepared first before it will be called as a dependency. In order to fix that, this is the time that we will use a container. You can select a container library of your choice [here](https://github.com/ziadoz/awesome-php#dependency-injection) and it must be implemented in [PSR-11](https://github.com/php-fig/container) standard.

Before adding it to the list of components for Slytherin to utilize, let us prepare the package first.

```php
$container = new Rougin\Slytherin\Container\Container;

$loader = new Twig_Loader_Filesystem('/your/folder/for/templates');

// Twig_Environment is now prepared as a dependency.
$twig = new Twig_Environment($loader);

// Set it as the dependency for the renderer.
$renderer = new Rougin\Slytherin\Template\TwigRenderer($twig);

$container->set('Rougin\Slytherin\Template\RendererInterface', $renderer);
```

After that, set it as the container in ```Application```.

```php
(new Rougin\Slytherin\Application($container))->run();
```

More on information about containers can be found [here](https://github.com/rougin/slytherin/wiki/Container).