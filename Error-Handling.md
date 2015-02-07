Autarky provides a way to manage a stack of error handlers.

At the core of this system is the `Autarky\Errors\ErrorHandlerManager` class, with which you'll make most of your interactions. You can get the instance of this class via `$app->getErrorHandler()` - for example, in a service provider:

	$errorHandlerManager = $this->app->getErrorHandler();

The manager keeps a doubly linked list of error handlers. This means you can add handlers to the end of the list or at the start. When an exception is thrown, the manager goes through the list and invokes all the appropriate handlers until something is returned from one of them.

If nothing is returned from any handlers, the grey default Symfony "Whoops, something went wrong" page will be displayed.

## Adding error handlers

To add error handlers, you need to add a service provider or configurator, get the error handler manager object and add the handler programmatically. The skeleton project since version 0.7 includes an ErrorHandlingConfigurator class which you can use to add various handlers. The error handler manager is injected via type-hinting in the constructor, and then in the `configure()` method, the error handler is added:

	$this->errorHandlerManager->appendHandler(function(Exception $exception) {
		$this->logger->error($exception);
	});

In this case, a simple callable is the handler. The type-hint of the callable (in this case, Exception) lets the manager know which types of exception the handler will manage. If the exception being thrown doesn't match the type-hint of the callable, the handler will not be invoked.

You don't need to pass a closure, you can also pass names of raw functions, callable arrays like `[object $object, string $method]`, and if you pass an array of `[string $className, srtring $method]`, the class will be resolved from the IOC container. Example:

	$this->errorHandlerManager->appendHandler(
		['MyApplication\ErrorLogger', 'logException']
	);

At any point in the handler callable, simply return null and the next handler will be invoked.

The two methods available on the error handler manager are `appendHandler` and `prependHandler`, which puts the handler passed at the end or start of the doubly linked list, respectively.

Handlers added to the start are usually ones that don't return a response to the end user. Some examples of error handlers that you may want to add to the start are handlers that log information about the error, or handlers that send alerts about critical errors.

Handlers added to the end of the list are ones that should return the "an error has occured" page to the end user.

In some cases this doesn't hold true. For example, you may not want to log or mail errors related to common causes such as "not found" errors, but simply display a "not found" page to the end user. In this case, you'd put the "not found"-handler at the start of the list.

The order in which you add handlers is also important. Check out this example:

	$this->errorHandlerManager->prependHandler($a);
	$this->errorHandlerManager->prependHandler($b);
	$this->errorHandlerManager->prependHandler($c);

Here, we prepend three handlers. The order in which they're invoked is `$c`, then `$b`, then `$a`. If we used `appendHandler` instead of `prependHandler`, the order would be switched.
