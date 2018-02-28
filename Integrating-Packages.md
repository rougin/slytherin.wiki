Integrating packages in Slytherin is simple, as long as the usage of interfaces that is introduced [here](https://github.com/rougin/slytherin/wiki/Using-Interfaces) was understood.

Before proceeding on how to integrate packages, it is important to have a [PSR-11 compliant container](https://github.com/php-fig/container) in order to resolve and store dependencies of a package.

## Example

[Twig](http://twig.sensiolabs.org) is a flexible and secure template engine. To integrate it to Slytherin, the [Renderer Interface](https://github.com/rougin/slytherin/blob/master/src/Template/RendererInterface.php) must be implemented to the said package. An example of this implementation can be found [here](https://github.com/rougin/slytherin/blob/master/src/Template/TwigRenderer.php).

```php
use Rougin\Slytherin\Container\Container;
use Rougin\Slytherin\Template\RendererInterface;
use Rougin\Slytherin\Template\TwigRenderer;

$path = (string) '/your/folder/for/templates';

$loader = new Twig_Loader_Filesystem($path);

$twig = new Twig_Environment($loader);

$renderer = new TwigRenderer($twig);

$container = new Container;

$container->set(RendererInterface::class, $renderer);
```

Notice that the ```Twig_Environment``` is used as a dependency but according to their [documentation](http://twig.sensiolabs.org/doc/intro.html#installation), it is needed to be prepared first before it will be called as a dependency. In order to use the package globally in the whole application, a container must be used as mentioned earlier.

More on information about containers can be found [here](https://github.com/rougin/slytherin/wiki/Container).