Autarky is a minimalist framework designed for the right mix of flexibility, speed of development and clean object oriented programming. Heavily inspired by Python's Flask, Autarky is a stripped down implementation of all the favourite things of my favourite frameworks - more micro than Silex, but with a lot of Laravel's rapid development, but without all the luggage and quirks that come with using a full-stack framework.

The main goal of the framework is to provide a thin, unopiniated routing and dependency injection layer that wraps around Symfony's HttpFoundation component. Anything that goes on beyond the routing is entirely up to the programmer - you simply map URLs to classes and methods, the configurable dependency injecting container resolves these classes and calls the methods, and the result is turned into a HTTP response.

The framework does not come with a database layer, mail library, cache layer, authentication service, queue services, translation service and so on - the implementation of these is entirely left up to you. Feel free to pick whichever libraries you like, write a serviceprovider for them and share them with the world.

Currently a work in progress - none of the class names, method names or naming conventions should be considered stable, so use at your own risk - but if you want to help shape a new framework, please put your ideas, thoughts and concerns in the github issues!

Features and design ideas include:

- No procedural code, everything can be wrapped in classes and callbacks
- Automatic dependency injection via typehinting in constructor parameters
- Interfaces for the router, templating engine, IoC container and config loader means you can easily swap out the default implementations with your own
- Service providers - easily add your own classes to the IoC container and configure the application in a modular fashion - makes for great package development
- Namespaced resources - shared namespace system between templates, config files and more to make it easy to split your application up or write re-usable packages
- Utilizes [Composer](https://getcomposer.org/) for package management and autoloading
- Utilizes [Symfony's HttpFoundation](http://symfony.com/doc/current/components/http_foundation/introduction.html) for easy handling of responses and requests as well as the [session](http://symfony.com/doc/current/components/http_foundation/sessions.html)
- Comes with an implementation of nikic's [FastRoute](https://github.com/nikic/FastRoute), a [very performant router](http://nikic.github.io/2014/02/18/Fast-request-routing-using-regular-expressions.html)
- Comes with [Twig](http://twig.sensiolabs.org/), the most robust and mature templating engine available in PHP
- Comes with [Symfony's event dispatcher](http://symfony.com/doc/current/components/event_dispatcher/introduction.html)
- Application-level middleware using [StackPHP](http://stackphp.com/)
- Easily testable - implementing HttpKernelInterface means we can utilize Symfony's BrowserKit and [DomCrawler](http://symfony.com/doc/current/components/dom_crawler.html) components, which makes system-level/functional testing a breeze. [Check out an example.](https://github.com/autarky/skeleton/blob/master/tests/ExampleTest.php)

### Creating a project

This repository contains the framework's core classes and tests. To create a new project using Autarky, we need to use [Composer](https://getcomposer.org/):

`composer create-project autarky/skeleton -s dev --prefer-dist /path/to/project`

This will set up a minimalist project for you to build on top of. You can show the demo page in your browser by setting up PHP's built-in web server and open "localhost:8000" in your favourite browser:

`php -S localhost:8000 -t /path/to/project/public`

Keep in mind that during version 0.x a lot of breaking changes may happen in minor version incrementations.


## Contact

Open an issue on GitHub if you have any problems or suggestions.


## License

The contents of this repository is released under the [MIT license](http://opensource.org/licenses/MIT).
