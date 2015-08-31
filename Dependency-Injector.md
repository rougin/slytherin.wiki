A dependency injector performs a [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) principle. It resolves the dependencies of your class and makes sure that the correct objects are injected when the class is instantiated.

In this example, let's create two classes like this:

```php
class Foo
{
    // ... Code
}

class Bar
{
    protected $foo;

    public function __construct(Foo $foo)
    {
        $this->foo = $foo;
    }
}
```

In order for ```Bar``` to have an instance of ```Foo```, we need to do this:

```php
$foo = new Foo;
$bar = new Bar($foo);
```

But what if you want to declare a class with a dependency that needs also a dependency to it? You need to that thing above again and again, which is tiring for a developer. In order to fix that problem, we need to use a dependency injector to resolve dependencies to classes easily.

```php
// ... Given that Foo and Bar classes were included

$injector = new DependencyInjector;

$bar = $injector->make('Bar');
```

That's a basic functionality of a dependency injector. Some libraries also provides more functionalities other than that. You can find a list of libraries that implement the dependency injection design pattern at [awesome-php](https://github.com/ziadoz/awesome-php#dependency-injection).

## Integration in Slytherin

To integrate a dependency injector to Slytherin, you will need to implement the component in a [DependencyInjectorInterface](https://github.com/rougin/slytherin/blob/master/src/Interfaces/DependencyInjectorInterface.php). Let's use [Auryn](https://github.com/rdlowrey/Auryn) in this example but it's up to you on what component you will choose.

**app/Components/Auryn.php**

```php
namespace App\Components;

use Auryn\Injector;
use Rougin\Slytherin\Interfaces\DependencyInjectorInterface;

class Auryn implements DependencyInjectorInterface
{
    protected $injector;

    public function __construct(Injector $injector)
    {
        $this->injector = $injector;
    }

    public function delegate($name, $callableOrMethodStr)
    {
        return $this->injector->delegate($name, $callableOrMethodStr);
    }

    public function make($name, array $args = array())
    {
        return $this->injector->make($name, $args);
    }
}
```

Then include it in the list of components.

**app/components.php**

```php
use App\Components\Auryn;
use Auryn\Injector;

return [
    'dependency_injector' => new Auryn(new Injector)
];
```