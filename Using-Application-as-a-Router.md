[[← "IntegrationInterface" Implementation|IntegrationInterface-Implementation]] | [[Using Interfaces →|Using-Interfaces]]

This kind of implementation is a use-case for creating quick Slytherin application without specifying anything. Since it is based on the `Application` class, the previously discussed implementations like the [[ContainerInterface|ContainerInterface-Implementation]] and [[IntegrationInterface|IntegrationInterface-Implementation]] can still be applied in this implementation.

## Example Code

The example code below can also be found from the [[The First "Hello World"|The-First-"Hello-World"]] page:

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

Then check the [Running the application](https://github.com/rougin/slytherin/wiki/Basic-Example#running-the-application) section on how to run the example code.

> [!NOTE]
> As the `Application` class is utilizing the `Router` class from `Routing` component, the defined methods of the latter can be used in the former.

## Integrating custom components

As using `IntegrationInterface` is an alternative for setting Slytherin's components, its important part is defining third-party custom implementations using Slytherin's defined interfaces. A guide for the list of Slytherin's interfaces can be found in the [[Using Interfaces|Using-Interfaces]] page.

[[← "IntegrationInterface" Implementation|IntegrationInterface-Implementation]] | [[Using Interfaces →|Using-Interfaces]]