An debugger (or an error handler) assists you in the detection and correction of errors in your applications.

Errors are a good way to display what is wrong in your application, from a developer's perspective. But it can be very dangerous to show a very detailed error message into production because it might get used as a information by hackers on how to gain access to your precious application. To fix that, you either disable error handling in PHP or use a library that will display a nice message when an error occurs.

## Example

To integrate an debugger to Slytherin, you will need to implement the component in an [Debugger Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/DebuggerInterface.php). Let us use [Whoops](http://filp.github.io/whoops/) in this example but it is up to you on what component you will choose.

```php
use Whoops\Run;
use Whoops\Handler\PrettyPageHandler;
use Rougin\Slytherin\Debug\DebuggerInterface;

/**
 * Debugger
 *
 * A simple implementation of a debugger built on top of
 * Filipe Dobreira's Whoops! - php errors for cool kids.
 *
 * http://filp.github.io/whoops
 * 
 * @package Slytherin
 * @author  Rougin Royce Gutib <rougingutib@gmail.com>
 */
class WhoopsDebugger implements DebuggerInterface
{
    /**
     * @var string
     */
    protected $environment = '';

    /**
     * @var \Whoops\Run
     */
    protected $whoops;

    /**
     * @param \Whoops\Run $whoops
     * @param string      $environment
     */
    public function __construct(Run $whoops, $environment = 'development')
    {
        $this->whoops = $whoops;
        $this->environment = $environment;
    }

    /**
     * Sets up the environment to be used.
     * 
     * @param  string $environment
     * @return void
     */
    public function setEnvironment($environment)
    {
        $this->environment = $environment;
    }

    /**
     * Registers the instance as a debugger.
     * 
     * @return object
     */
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

Set it as an error handler component via ```Components``` after.

```php
$components = new Rougin\Slytherin\Components;

$components->setDebugger(
    new Rougin\Slytherin\Debug\WhoopsDebugger(new Whoops\Run)
);
```