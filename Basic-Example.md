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

// Load the Composer autoloader ----
$root = dirname(dirname(__DIR__));

require "$root/vendor/autoload.php";
// ---------------------------------

// Create a new application instance ---
$app = new Application;
// -------------------------------------

// Create a new HTTP route ---
$app->get('/', function ()
{
    return 'Hello world!';
});
// ---------------------------

// Run the application ---
echo $app->run();
// -----------------------
```

## Running the application

To run the above-written code, use the PHP's built-in web server:

``` bash
$ php -S localhost:8000 -t app/web
```

After running the server, open a web browser and access to [http://localhost:8000](http://localhost:8000). It should show a `Hello world!` text in the said web browser.

## Using various implementations

The example code above is one of the ways Slytherin can be implemented as one of its goals is not to be confined in a current structure to improve its code maintainability and reusability. The mentioned implementation concepts will be explained in detail in the [[Implementations|ContainerInterface-Implementation]] page.