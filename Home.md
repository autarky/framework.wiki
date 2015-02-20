Autarky is a minimalist framework designed for the right mix of flexibility, speed of development and clean object oriented programming. Heavily inspired by Python's Flask, Autarky is a stripped down implementation of all the favourite things of my favourite frameworks - more micro than Silex, but with a lot of Laravel's rapid development, but without all the luggage and quirks that come with using a full-stack framework.

The main goal of the framework is to provide a thin, unopiniated routing and dependency injection layer that wraps around Symfony's HttpFoundation component. Anything that goes on beyond the routing is entirely up to the programmer - you simply map URLs to classes and methods, the configurable dependency injecting container resolves these classes and calls the methods, and the result is turned into a HTTP response.

The framework does not come with a database layer, mail library, cache layer, authentication service, queue services, translation service and so on - the implementation of these is entirely left up to you. Feel free to pick whichever libraries you like, write a serviceprovider for them and share them with the world.

Currently a work in progress - none of the class names, method names or naming conventions should be considered stable, so use at your own risk - but if you want to help shape a new framework, please put your ideas, thoughts and concerns in the github issues!

Features and design ideas include:

- No procedural code, everything can be wrapped in classes and callbacks
- Intelligent service/dependency injection container - automatic dependency injection via typehinting in constructor parameters, powerful factory definitions
- Utilizes [Composer](https://getcomposer.org/) for package management and autoloading
- Utilizes [Symfony's HttpFoundation](http://symfony.com/doc/current/components/http_foundation/introduction.html) for easy handling of responses and requests as well as [session management](http://symfony.com/doc/current/components/http_foundation/sessions.html)
- Comes with an implementation of nikic's [FastRoute](https://github.com/nikic/FastRoute), a [very performant router](http://nikic.github.io/2014/02/18/Fast-request-routing-using-regular-expressions.html)
- Application-level middleware using [StackPHP](http://stackphp.com/)
- Seamless integration with [Twig](http://twig.sensiolabs.org/), the most robust and mature templating engine available in PHP
- Connection manager for management and lazy instantiation of PDO objects
- Easily testable - implementing HttpKernelInterface means you can utilize Symfony's BrowserKit and [DomCrawler](http://symfony.com/doc/current/components/dom_crawler.html) components, which makes system-level/functional testing a breeze. [Check out an example.](https://github.com/autarky/skeleton/blob/master/tests/ExampleTest.php)

### Creating a project

This repository contains the framework's core classes and tests. To create a new project using Autarky, we need to use [Composer](https://getcomposer.org/):

`composer create-project autarky/skeleton -s dev --prefer-dist /path/to/project`

This will set up a minimalist project for you to build on top of. You can show the demo page in your browser by setting up PHP's built-in web server and open "localhost:8000" in your favourite browser:

`php -S localhost:8000 -t /path/to/project/web`

Keep in mind that during version 0.x a lot of breaking changes may happen in minor version incrementations. The [releases](https://github.com/autarky/framework/releases) page will contain upgrade instructions and changes.


## Contact

Open an issue on GitHub if you have any problems or suggestions.

Contact [Andreas Lutro](https://github.com/anlutro) personally for potential security issues.


## License

The contents of this repository is released under the [MIT license](http://opensource.org/licenses/MIT).
