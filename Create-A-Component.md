To create a new component, it must be extended in an `AbstractComponent` class. The said class is also implemented in `ComponentInterface` in order to interact in the Slytherin application. As told in the [Using Interfaces](https://github.com/rougin/slytherin/wiki/Using-Interfaces) page, the custom component can be classified as the following types below:

* `dispatcher`
* `debugger`
* `http`
* `middleware`

If the component does not belong to the said types, you can ignore it.

## Example

To add as a component in the Slytherin application, it must be passed through `ComponentCollector` class.

``` php
$components = [ 'Acme\Components\MyNewComponent' ];

$collector = Rougin\Slytherin\Component\Collector::get(
```