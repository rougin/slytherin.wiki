## Installation

The Slytherin package can be installed through [Composer](https://getcomposer.org/):

``` bash
$ composer require rougin/slytherin
```

## Example Code

Below is an example code for creating a simple Slytherin-based application. Note that the implementation below is not official as it can be changed depending on the use cases of a project:

``` php
// app/web/index.php

use Rougin\Slytherin\Application;

require 'vendor/autoload.php';

// Create a new application instance ---
$app = new Application;
// -------------------------------------

// Create a new HTTP route ---
$app->get('/', function ()
{
    return 'Hello world!';
});
// ---------------------------

// Then run the application after ---
echo $app->run();
// ----------------------------------
```

To run the above-written code, use the PHP's built-in web server:

``` bash
$ php -S localhost:8000 -t app/web
```

After running the server, open a web browser and access to [http://localhost:8000](http://localhost:8000). It should show a `Hello world!` text in the said web browser.

## Various Implementations

The above-mentioned example is one of the ways Slytherin can be implemented in a system application as one of its goals is not to be confined in a current structure be improve its code maintainability and reusability. The mentioned implementation concepts will be explained in detail in the [[Implementations|ContainerInterface-Implementation]] page.