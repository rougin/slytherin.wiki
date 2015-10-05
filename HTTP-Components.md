In PHP, there are built in functions that can work in HTTP. However, if you need to implement it in a nice and clean way, you will need a library with a nice object-oriented interface that can be integrated easily to your application.

## Example

In integrating HTTP component to Slytherin, you need to implement them in [Request](https://github.com/rougin/slytherin/blob/master/src/Interfaces/Http/RequestInterface.php) and [Response](https://github.com/rougin/slytherin/blob/master/src/Interfaces/Http/ResponseInterface.php) interfaces.

Why do we need to implement an HTTP component if we can have it in a one cool class? They are needed to be seperated because of the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). In object-oriented programming, the _single responsibility principle_ states that every class should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated by the class. All its services should be narrowly aligned with that responsibility.