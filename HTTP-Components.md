In PHP, there are built in functions that can work in HTTP. There is also a list of functions that are related to it and it can be found [here](http://php.net/manual/en/ref.http.php). However, if you need to implement it in a nice and clean way, you will need a library with a nice object-oriented interface that can be integrated easily to your application.

## Example

To integrate a HTTP component to Slytherin, you need to implement them in both [Request](https://github.com/rougin/slytherin/blob/master/src/Interfaces/Http/RequestInterface.php) and [Response](https://github.com/rougin/slytherin/blob/master/src/Interfaces/Http/ResponseInterface.php) interfaces.

Why do we need to implement a HTTP component if we can have it in a one cool class? They are needed to be seperated because of the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). In object-oriented programming, the said principle states that every class should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated by the class. All its services should be narrowly aligned with that responsibility.

With that principle, it's easier for you to debug a certain problem in a class because you can easily determine the responsibility that is included to it.