## Formulating an Implementation

The previous pages in the `Getting Started` guide should cover all the features of Slytherin. Once the concepts were familiarized and understood, it is now okay to proceed with preparing the directory structure of a new Slytherin application.

Since Slytherin is designed to be extensible and easy to integrate with other PHP packages, there are no defined directory structure nor best practices as each project has its own needs and requirements to be fulfilled. With this, A Slytherin-based project can be implemented but not limited to the following implementations:

| Implementation          | Description                                                                                                                         |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `ContainerInterface`    | Responsible for the automagic resolutions of the Slytherin's core components. It is based on the `PSR-11` standard.                 |
| `Components`            | The classic implementation of Slytherin prior to the `PSR-11` standard. It contains simple setters for Slytherin's core components. |
| `IntegrationInterface`  | Similar to `ContainerInterface` implementation but it can be used for integrating third-party packages seamlessly to Slytherin.     |
| `Application`/`Routing` | Previously known as `Application`, it is a quick implementation for creating Slytherin applications without specifying anything.    |

> [!NOTE]
> These are the only available implementations that are being currently used in Slytherin. It can be expanded into other implementations and the specified implementations can co-exist with each other.