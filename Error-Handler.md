In PHP, there are built in functions that can work in HTTP. There is also a list of functions that are related to it and it can be found [here](http://php.net/manual/en/ref.http.php). However, if you need to implement it in a nice and clean way, you will need a library with a nice object-oriented interface that can be integrated easily to your application.

## Example

To integrate a HTTP component to Slytherin, you need to implement them in both [Request](https://github.com/rougin/slytherin/blob/master/src/Http/RequestInterface.php) and [Response](https://github.com/rougin/slytherin/blob/master/src/Http/ResponseInterface.php) interfaces.

Why do we need to implement two classes for a HTTP component if we can have it in a one cool class? They are needed to be seperated because of the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). In object-oriented programming, the said principle states that every class should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated by the class. All its services should be narrowly aligned with that responsibility.

With that principle, it's easier for you to debug a certain problem in a class because you can easily determine the responsibility that is included to it.

```php
use Http\HttpRequest;
use Rougin\Slytherin\Http\RequestInterface;

/**
 * Request
 *
 * A simple implementation of a HTTP request library built on top of
 * Patrick Louys' HTTP Component.
 *
 * https://github.com/PatrickLouys/http
 * 
 * @package Slytherin
 * @author  Rougin Royce Gutib <rougingutib@gmail.com>
 */
class Request implements RequestInterface
{
    protected $request;

    public function __construct(HttpRequest $request)
    {
        $this->request = $request;
    }

    public function getMethod()
    {
        return $this->request->getMethod();
    }

    public function getPath()
    {
        return $this->request->getPath();
    }
}
```

```php
use Http\HttpResponse;
use Rougin\Slytherin\Http\ResponseInterface;

/**
 * Response
 *
 * A simple implementation of a HTTP response library built on top of
 * Patrick Louys' HTTP Component.
 *
 * https://github.com/PatrickLouys/http
 */
class Response implements ResponseInterface
{
    protected $response;

    public function __construct(HttpResponse $response)
    {
        $this->response = $response;
    }

    public function setContent($content)
    {
        return $this->response->setContent($content);
    }

    public function setStatusCode($code, $text = null)
    {
        return $this->response->setStatusCode($code, $text);
    }

    public function getContent()
    {
        return $this->response->getContent();
    }
}
```

Set it as a HTTP component via ```ComponentCollection``` after.

```php
$components = new Rougin\Slytherin\ComponentCollection;

// ...

$components->setHttp(
    $injector->make('Rougin\Slytherin\Http\Request'),
    $injector->make('Rougin\Slytherin\Http\Response')
);
```

**NOTE**: If you included a dependency injector as a component, you can also do like the example above. It can saves your time from setting parameters for the component.