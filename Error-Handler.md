An error handler allows you to customize what happens if your code results in an error.

Errors are a good way to display what is wrong in your application, from a developer's perspective. But it can be very dangerous to show a very detailed error message into production because it might get used as a information by hackers on how to gain access to your precious application. To fix that, you either disable error handling in PHP or use a library that will display a nice message when an error occurs.

## Integration in Slytherin

To integrate an error handler to Slytherin, you will need to implement the component in a [Error Handler Interface](https://github.com/rougin/slytherin/blob/master/src/Interfaces/ErrorHandlerInterface.php). Let's use [Whoops](http://filp.github.io/whoops/) in this example but it's up to you on what component you will choose.

**src/Components/Whoops.php**

```php

namespace App\Components;

use Rougin\Slytherin\Interfaces\ErrorHandling\ErrorHandlerInterface;
use Whoops\Run;
use Whoops\Handler\PrettyPageHandler;

class Whoops implements ErrorHandlerInterface
{
    protected $environment;
    protected $whoops;

    public function __construct(Run $whoops)
    {
        $this->whoops = $whoops;
    }

    public function setEnvironment($environment)
    {
        $this->environment = $environment;
    }

    public function display()
    {
        if ($this->environment !== 'production') {
            $this->whoops->pushHandler(new PrettyPageHandler);
        } else {
            $this->whoops->pushHandler(function ($e) {
                echo 'Friendly error page and send an email to the developer';
            });
        }

        return $this->whoops->register();
    }
}
```

Then include it in the list of components.

**app/components.php**

```php
use App\Components\Whoops;
use Whoops\Run;

return [
    'error_handler' => new Whoops(new Run)
];
```