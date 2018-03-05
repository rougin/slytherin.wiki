A [container](https://en.wikipedia.org/wiki/Container_(abstract_data_type)) stores defined class objects that can be used later.

```php
class Foo
{
    public function baz()
    {
        // ...
    }
}

class Bar
{
    protected $foo;

    public function __construct(Foo $foo)
    {
        $this->foo = $foo;
    }

    public function booz()
    {
        return $this->foo->baz();
    }
}
```

This is the implementation for ```Bar``` to have an instance of ```Foo```:

```php
$foo = new Foo;

$bar = new Bar($foo);
```

To access the said class, it needs to be implemented again which is cumbersome to a developer. The solution for this is to store it into a container so it can be accessed anywhere.

```php
// ... Given that Foo and Bar classes were included

$container = new Rougin\Slytherin\Container\Container;

$container->set('Bar', $bar);

$new = $container->get('Bar'); // Returns an instance of Bar
```

The implementation above covers the basic functionality of a container. Some packages also provides additional functionalities like resolving dependencies and more. A list of packages that implement the dependency injection design pattern at can be seen at the [awesome-php](https://github.com/ziadoz/awesome-php#dependency-injection) repository.

## Example

To integrate a container to Slytherin, it must be implemented in the [PSR-11](https://github.com/php-fig/container) standard. An example of this implementation can be found [here](https://github.com/rougin/slytherin/blob/master/src/Container/Container.php).

```php
$container = new Rougin\Slytherin\Container\Container;

// Define your classes and dependencies here...

(new Rougin\Slytherin\Application($container))->run();
```