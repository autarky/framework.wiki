Autarky comes with a cascading environment-based configuration system that makes it easy to manage a global and environment-specific configurations.

First of all, take a look at the call to `$app->setEnvironment()` in the default skeleton app/start.php file. The return value of the closure passed in here should be a string, and this will be the name of the environment the application runs under. This can be strings such as 'production', 'staging', 'local' and so on.

All the files located directly in app/config are always loaded first. Then, if app/config/{ENVIRONMENT} exists, files located there are loaded and override the global values. The config arrays are merged using a simple `array_merge`, so only top-level array keys can be overriden.

Out of the box, Autarky supports PHP array-based config files, but this can be replaced with anything you want.