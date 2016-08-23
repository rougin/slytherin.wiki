A debugger (or an error handler) assists you in the detection and correction of errors in your applications.

Errors are a good way to display what is wrong in your application, from a developer's perspective. But it can be very dangerous to show a very detailed error message into production because it might get used as a information by hackers on how to gain access to your precious application. To fix that, you either disable error handling in PHP or use a package that will display a nice message when an error occurs.

## Example

To integrate an debugger to Slytherin, you will need to implement the component in an [Debugger Interface](https://github.com/rougin/slytherin/blob/master/src/Debug/DebuggerInterface.php). Let us use [Whoops](http://filp.github.io/whoops/) in this example but it is up to you on what component you will choose. The example of this implementation can be found [here](https://github.com/rougin/slytherin/blob/master/src/Debug/Whoops/WhoopsDebugger.php).

Set it as an debugger component via ```Component\Collection``` afterwards.

```php
$components = new Rougin\Slytherin\Component\Collection;

$components->setDebugger(
    new Rougin\Slytherin\Debug\Whoops\Debugger(new Whoops\Run)
);
```