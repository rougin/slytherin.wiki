To create a new component, it must be extended in an `AbstractComponent` class. The said class is also implemented in `ComponentInterface` in order to interact in the Slytherin application. As told in the [Using Interfaces](https://github.com/rougin/slytherin/wiki/Using-Interfaces) page, the custom component can be classified as the following types below:

* `dispatcher`
* `debugger`
* `http`
* `middleware`

If the component does not belong to the said types, you can ignore it.

## Example

The following example is a HTTP component. Although you can use the `$components->setHttp` method as stated in [HTTP](https://github.com/rougin/slytherin/wiki/HTTP) page, setting your components and including it into an array enables to you add or remove components without changing the code in bootstraping your application.

``` php
namespace Acme\Components;

use Acme\Http\Request;
use Acme\Http\Response;
use Interop\Container\ContainerInterface;
use Rougin\Slytherin\Component\AbstractComponent;

class HttpComponent extends AbstractComponent
{
    /**
     * Type of the component:
     * dispatcher, debugger, http, middleware
     *
     * @var string
     */
    protected $type = 'http';

    /**
     * @var \Psr\Http\Message\ServerRequestInterface
     */
    protected $request;

    /**
     * @var \Psr\Http\Message\ResponseInterface
     */
    protected $response;

    /**
     * Returns an instance from the named class.
     *
     * @return mixed
     */
    public function get()
    {
        $this->request  = new Request;
        $this->response = new Response;

        return [ $this->request, $this->response ];
    }

    /**
     * Sets the component and add it to the container of your choice.
     *
     * @param  \Interop\Container\ContainerInterface $container
     * @return void
     */
    public function set(ContainerInterface &$container)
    {
        $container->add('Psr\Http\Message\ServerRequestInterface', $this->request);
        $container->add('Psr\Http\Message\ResponseInterface', $this->response);
    }
}
```

If you want the component to be added in the container, kindly include a code in `set` method. For the `get` method, it is used in getting instances from the said components types.

To add as a component in the Slytherin application, it must be passed through `Component\Collector` class.

``` php
$components  = [ 'Acme\Components\HttpComponent', 'Acme\Components\MyNewComponent' ];
$container   = new Rougin\Slytherin\IoC\Vanilla\Container;
$collection  = Rougin\Slytherin\Component\Collector::get($container, $components);
$application = new Rougin\Slytherin\Application($collection);

$application->run();
```