Autarky comes with a very simplistic router out of the box, based on top of [nikic's FastRoute](https://github.com/nikic/FastRoute). Much of the syntax and rules are the same, especially those relating to route parameters.

**Note:** As FastRoute is primarily a showcase of speedy router implementations and not necessarily a clean/solid router library, the routing part of the framework is the most likely to change in the future.

Routes can be added in two ways - either programatically, preferably inside an `$app->config` call to make sure that the routes are registered when the framework is fully booted:

```
$app->config(function() {
	$router->addRoute('GET', '/', 'Application\ExampleController:exampleAction', 'first.route');
});
```

Or by adding them to the routes.php config file:

```
	'second.route' => [
		'method'  => 'GET',
		'path'    => '/bar/{v1}',
		'handler' => 'Application\ExampleController:otherAction',
	],
```

The method you map the route to in your controller should accept the route parameters as method arguments. Keep in mind that the route parameter names *have* to match exactly - `{foo}` means the controller method must take a `$foo` argument.

In addition to route paramters, your controller methods can type-hint any argument to the `Symfony\Component\HttpFoundation\Request` class to receive the request instance. This can be useful if you need to access the request headers, query strings or something else.
