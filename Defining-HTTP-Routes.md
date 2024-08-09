## How an HTTP Route Works

Based on the previous [[guide|First-"Hello-World"]], the sample code provided a definition of an HTTP route:

``` php
// app/index.php

// ...

// Define an HTTP route ---
$app->get('/', function ()
{
    return 'Hello world!';
});
// ------------------------

// ...
```

From the context in web development, an HTTP route defines which action to run from the incoming URL:

```
START ──► User requests “/” in the URL
──► Request received by Slytherin
──► Slytherin checks if the “/” request URL is a valid route
──► Returns the response “Hello world!” to the user ──► END
```

> [!NOTE]
> In the application life cycle of Slytherin, the incoming request shall always return its corresponding response.

## Creating an HTTP route

To create a simple HTTP route, kindly specify the URL that needs to be provided from the request first then the action that will be run if the request URL matched:

``` php
$app->{METHOD}($url, $action);
```

> [!NOTE]
> The `{METHOD}` can be replaced with the available HTTP methods below currently being supported by Slytherin. The said HTTP methods can be found below in the next section.

``` php
// app/index.php

// ...

$app->get('/hello', function ()
{
    return 'Hello!';
});

// ...
```

From the web browser, open the link below and it should return the text `Hello!`:

```
http://localhost:8000/hello
```

## Available HTTP Methods