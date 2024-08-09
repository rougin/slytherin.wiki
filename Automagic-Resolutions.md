## Resolving Route Actions

Slytherin supports resolution of parameters in an HTTP route action without the need of instantiation one of its specified parameters (e.g., `new Hello`). To automagically create class instances, kindly specify the name of the class to its respective argument:

``` php
// app/index.php

// ...

class Hello
{
    public function greet($name)
    {
        return 'Hello ' . $name . '!';
    }
}

/**
 * The $hello argument will be instantiated with the
 * Hello class, without need to code "new Hello" to it.
 */
$app->get('/hi/{name}', function ($name, Hello $hello)
{
    return $hello->greet($name);
});

// ...
```