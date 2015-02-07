Autarky comes with a cascading environment-based configuration system that makes it easy to manage a global and environment-specific configurations.

First of all, take a look at the closure that is `$env` in the default skeleton app/start.php file. The return value of the closure passed in here should be a string, and this will be the name of the environment the application runs under. This can be strings such as 'production', 'staging', 'local' and so on.

All the files located directly in app/config are always loaded first. Then, if app/config/{ENVIRONMENT} exists, files located there are loaded and override the global values. The config arrays are merged using a simple `array_merge`, so only top-level array keys can be overriden.

If you're using any packages that have service providers that add their own config files via `$config->addNamespace('my-namespace', $path)`, you can override this package's config files by putting files into `app/config/my-namespace` or `app/config/{ENVIRONMENT}/my-namespace`.

Out of the box, Autarky supports PHP array-based config files as well as YML/YAML files. You can have PHP and YML files in the same directory and they will both load fine. You usually want to use PHP files where you need some sort of programming capabilities (like re-using variables, grabbing environment variables, or finding the root path of the project using PHP constants like `__DIR__`), whereas YAML is well suited for static data.

> Note that the "path" config file currently cannot be YML.
