Integrating libraries in Slytherin is cool and simple, as long as you understand the usage of interfaces that is introduced [here](https://github.com/rougin/slytherin/wiki/Using-Interfaces). Before we proceed on how to integrate libraries/components, it is important that you must have a dependency injector in order to resolve the dependencies of the library of your choice. It is also okay not to have it but you will having a hard time implementing a library to Slytherin without it.

Also, always use interfaces, as described as **I** in [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)). If the interface that you want does not exists, just create one and make a pull request here if that interface can be applied to list of libraries.

In this example, we will use [Twig](http://twig.sensiolabs.org/) as the library and Slytherin's [Renderer Interface](https://github.com/rougin/slytherin/blob/master/src/Interfaces/RequestInterface.php) for its interface:

**app/Components/Twig.php**

```php
namespace App\Components;

use Rougin\Slytherin\Interfaces\RendererInterface;
use Twig_Environment;

class Twig implements RendererInterface
{
    protected $renderer;

    public function __construct(Twig_Environment $renderer)
    {
        $this->renderer = $renderer;
    }

    /**
     * Renders a template
     *
     * @param  string $template
     * @param  array  $data
     * @return string
     */
    public function render($template, $data = [])
    {
        return $this->renderer->render("$template.html", $data);
    }
}

```

You will notice that the *Twig_Environment* is used as a dependency but according to the their [documentation](http://twig.sensiolabs.org/doc/intro.html#installation), it is needed to be prepared before it will be loaded. In order to fix that, this is the time that we will use a dependency injector. For this example, we will use [Auryn](https://github.com/rdlowrey/Auryn) and implement this library using the [Dependency Injector Interface](https://github.com/rougin/slytherin/blob/master/src/Interfaces/DependencyInjectorInterface.php).

**app/Components/Auryn.php**

```php
namespace App\Components;

use Auryn\Injector;
use Rougin\Slytherin\Interfaces\DependencyInjectorInterface;

class Auryn implements DependencyInjectorInterface
{
    protected $injector;

    public function __construct(Injector $injector)
    {
        $this->injector = $injector;
    }

    public function alias($original, $alias)
    {
        return $this->injector->alias($original, $alias);
    }

    public function define($name, array $args)
    {
        return $this->injector->define($name, $args);
    }

    public function delegate($name, $callableOrMethodStr)
    {
        return $this->injector->delegate($name, $callableOrMethodStr);
    }

    /**
     * Instantiate/provision a class instance
     *
     * @param  string $name
     * @param  array  $args
     * @return mixed
     */
    public function make($name, array $args = array())
    {
        return $this->injector->make($name, $args);
    }

    public function share($nameOrInstance)
    {
        return $this->injector->share($nameOrInstance);
    }
}
```

Then include it in the list of components.

**app/config/components.php**

```php
use App\Components\Auryn;
use Auryn\Injector;

return [
    ...
    'dependency_injector' => new Auryn(new Injector),
    ...
];
```

After installing the components, let's make *Twig_Environment* be prepared as a dependency.

**app/config/dependencies.php**

```php
$components = require 'components.php';

$injector = $components['dependency_injector'];

....

$injector->delegate('Twig_Environment', function () use ($injector) {
    $loader = new Twig_Loader_Filesystem(APP . '/resources/views');
    $twig = new Twig_Environment($loader);

    return $twig;
});

return $injector;
```

With that, you can now use Twig as a dependency to any class that you want include to it. More on information about dependency injector can be found [here](https://github.com/rougin/slytherin/wiki/Dependency-Injector).