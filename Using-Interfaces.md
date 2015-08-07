To make Slytherin working, we need to find the certain libraries or components that can be applied to the following types below:

* Dependency Injector
* Error Handler
* Renderer (Optional)
* Request
* Response
* Router

Including a library/component requires us to use an *interface*. It is used as a bridge for a library/component to actually interact with Slytherin. For example, we have a library named *FooError* and it is a error handler library. For us to include it with Slytherin, we must create a class and implement it to a *ErrorHandlerInterface* as provided by Slytherin.

**src/Components/FooError.php**

```php
<?php

namespace App\Components;

use Rougin\Slytherin\Interfaces\ErrorHandlerInterface;
use Foo\Error;

class FooError implements ErrorHandlerInterface
{
    protected $environment;
    protected $error;

    public function __construct(Error $error)
    {
        $this->error = $error;
    }

    /**
     * Sets up the environment to be used
     * 
     * @param  string $environment
     * @return void
     */
    public function setEnvironment($environment)
    {
        $this->environment = $environment;
    }

    /**
     * Registers the instance as an error handler.
     * 
     * @return object
     */
    public function display()
    {
        if ($this->environment !== 'production') {
            $this->error->loadHandler();
        } else {
            $this->whoops->addHandler(function ($e) {
                echo 'Friendly error page and send an email to the developer';
            });
        }

        return $this->error->run();
    }
}
```

Then include it the **app/config/components.php**

**app/config/components.php**

```php
use App\Components\FooError;
use Foo\Error;

return [
    ...
    'error_handler' => new FooError(new Error),
    ...
];
```

The steps is also the same on other required components to be included. With the use of interfaces, this makes Slytherin extensible to other libraries or components that you want.