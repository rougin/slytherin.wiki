[[← Using Interfaces|Using-Interfaces]] | [[Components Collection →|Collection]]

As discussed from the [[Using Interfaces|Using-Interfaces]] page, custom components require its respective defined interface to be able to integrate a custom component to the Slytherin core. Integrating components require a [PSR-11](https://www.php-fig.org/psr/psr-11/)-compliant container.

## Example Integration

[Twig](http://twig.sensiolabs.org) is one of the third-party template engines that has a built-in support in Slytherin. To integrate the said third-party package to Slytherin, the interface `Rougin\Slytherin\Template\RendererInterface` must be implemented to the said package:

``` php
namespace Rougin\Slytherin\Template;

class TwigRenderer implements RendererInterface
{
    /**
     * @var \Twig\Environment
     */
    protected $twig;

    // ...

    /**
     * Renders a template.
     *
     * @param  string               $template
     * @param  array<string, mixed> $data
     * @param  string               $extension
     * @return string
     */
    public function render($template, array $data = array(), $extension = 'html')
    {
        return $this->twig->render("$template.$extension", $data);
    }
}
```

```php
// app/web/index.php

use Rougin\Slytherin\Container\Container;
use Rougin\Slytherin\Template\RendererInterface;
use Rougin\Slytherin\Template\TwigRenderer;

// ...

$path = __DIR__ . '/templates/directory';

$loader = new Twig_Loader_Filesystem($path);

$twig = new Twig_Environment($loader);

$renderer = new TwigRenderer($twig);

$container = new Container;

$container->set(RendererInterface::class, $renderer);
```

In the example code above, ```Twig_Environment``` is used as a dependency but according to Twig's [documentation](http://twig.sensiolabs.org/doc/intro.html#installation). The said class must be defined prior to its integration to the `RendererInterface`.

> [!NOTE]
> A detailed description about the concept of dependency injection containers can be found in the [[Container|Container]] page.

## Using the `Components` class

If the application structure uses the `Components` class, the custom component can be defined in its available mutators:

``` diff
 // app/web/index.php

-use Rougin\Slytherin\Container\Container;
-use Rougin\Slytherin\Template\RendererInterface;
+use Rougin\Slytherin\Components;
 use Rougin\Slytherin\Template\TwigRenderer;

 // ...

 $renderer = new TwigRenderer($twig);

-$container = new Container;
+$components = new Components;

 // Sets the instance to the RendererInterface -------
-$container->set(RendererInterface::class, $renderer);
+$components->setTemplate($renderer);
 // --------------------------------------------------
```

> [!TIP]
> More information can be found in the [[Collection|Collection]] page regarding its available accessors and mutators.

## Using pre-defined Integrations

If a specified third-party package is supported by Slytherin, a component integration can be used to improve the maintainability of the application code:

``` diff
 // app/web/index.php

+use Rougin\Slytherin\Application;
 use Rougin\Slytherin\Components;
-use Rougin\Slytherin\Template\TwigRenderer;
+use Rougin\Slytherin\Configuration;
+use Rougin\Slytherin\Template\RendererIntegration;

 // ...

+$config = new Configuration;
+
+$app = new Application;
+
 // Defines the Twig_Environment instance ---
 $path = __DIR__ . '/templates/directory';

-$loader = new Twig_Loader_Filesystem($path);
-
-$twig = new Twig_Environment($loader);
+$config->set('app.views', $path);

-$renderer = new TwigRenderer($twig);
+$twig = new RendererIntegration;
 // -----------------------------------------

 $components = new Components;

 // Sets the instance to the RendererInterface -------
-$components->setTemplate($renderer);
+$app->integrate($twig, $config)->run();
 // --------------------------------------------------
```

## Other defined components

Each implementation strategies discussed above can also be seen in each of the component documentation in the [[Components|Collection]] section.

[[← Using Interfaces|Using-Interfaces]] | [[Components Collection →|Collection]]