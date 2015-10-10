An error handler allows you to customize what happens if your code results in an error.

Errors are a good way to display what is wrong in your application, from a developer's perspective. But it can be very dangerous to show a very detailed error message into production because it might get used as a information by hackers on how to gain access to your precious application. To fix that, you either disable error handling in PHP or use a library that will display a nice message when an error occurs.

## Example

To integrate an error handler to Slytherin, you will need to implement the component in an [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/ErrorHandler/ErrorHandlerInterface.php). Let us use [Whoops](http://filp.github.io/whoops/) in this example but it is up to you on what component you will choose.

```php
use Whoops\Run;
use Whoops\Handler\PrettyPageHandler;
use Rougin\Slytherin\ErrorHandler\ErrorHandlerInterface;

/**
 * Whoops Error Handler
 *
 * PHP errors for cool kids.
 *
 * http://filp.github.io/whoops
 * 
 * @package Slytherin
 * @author  Rougin Royce Gutib <rougingutib@gmail.com>
 */
class Whoops implements ErrorHandlerInterface
{
    protected $environment;
    protected $whoops;

    public function __construct(Run $whoops, $environment = 'development')
    {
        $this->whoops = $whoops;
        $this->environment = $environment;
    }

    public function setEnvironment($environment)
    {
        $this->environment = $environment;
    }

    public function display()
    {
        error_reporting(E_ALL);

        if ($this->environment !== 'production') {
            $this->whoops->pushHandler(new PrettyPageHandler);
        } else {
            $this->whoops->pushHandler(function () {
                echo 'Friendly error page and send an email to the developer';
            });
        }

        return $this->whoops->register();
    }
}
```

Set it as an error handler component via ```ComponentCollection``` after.

```php
$components = new Rougin\Slytherin\ComponentCollection;

$components->setErrorHandler(
    new Rougin\Slytherin\ErrorHandler\Whoops(new Whoops\Run)
);
```