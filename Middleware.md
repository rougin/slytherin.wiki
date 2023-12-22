Although this is an optional component to Slytherin, the `Middleware` component is being used through the usage of its interfaces. The main goal of a middleware is to manipulate both the incoming HTTP request and the outgoing HTTP response.

## Concept

There is a [Medium post](https://medium.com/legacybeta/the-role-of-middleware-in-php-frameworks-c80b988d4273) that describes the usage of middlewares and its importance in PHP frameworks.

## Example Code

To create a middleware, the middleware must be implemented in `MiddlewareInterface`:

``` php
namespace Rougin\Sample;

use Psr\Http\Message\ServerRequestInterface;
use Rougin\Slytherin\Middleware\HandlerInterface;
use Rougin\Slytherin\Middleware\MiddlewareInterface;

class Hello implements MiddlewareInterface
{
    public function process(ServerRequestInterface $request, HandlerInterface $handler)
    {
        $response = $handler->handle($request);

        $response->getBody()->write('Hello world!');

        return $response;
    }
}
```

> [!NOTE]
> The example middleware above is currently implemented in Slytherin's own `MiddlewareInterface`. However, other middlewares that implements on the variants of the [PSR-15](https://www.php-fig.org/psr/psr-15/) standard (`http-interop/http-middleware` or `psr/http-server-middleware`) are also supported by converting them back to the built-in `MiddlewareInterface` of Slytherin.