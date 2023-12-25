This kind of implementation is perfect for creating quick HTTP routes within the `Application` instance. Since it is based on the `Application` class, the previously discussed implementations like the [[ContainerInterface|ContainerInterface-Implementation]] and [[IntegrationInterface|IntegrationInterface-Implementation]] can still be applied.

## Integrating custom components

As using `IntegrationInterface` is an alternative for setting Slytherin's components, its important part is defining third-party custom implementations using Slytherin's defined interfaces. A guide for the list of Slytherin's interfaces can be found in the [[Using Interfaces|Using-Interfaces]] page.