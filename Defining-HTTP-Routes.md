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
User requests “/” in the URL ──► Request received by Slytherin ──► Slytherin checks if the “/” request URL is a valid route ──► Returns the response “Hello world!” to the user
```

> [!NOTE]
> In the application life cycle of Slytherin, the incoming request shall always return its corresponding response.

## Creating an HTTP route

## Available HTTP Methods