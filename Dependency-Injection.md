Dependency injection is one of the core values of the framework. Laravel 4 set the bar with its auto-dependency injection on most classes, and Autarky follows the same ideas.

If you have a main class that has a dependency that is another class, if you type-hint against the dependency class in the main class's constructor, the dependency will automatically be resolved when you ask the IoC container to provide an instance of the main class.

This resolving works recursively, so you can have deep hierarchies of cascading classes, and by using shared instances you can have the same instance of a particular class shared across the entire application.

Controllers in Autarky are always resolved from the IoC container, which means that you can define a top-level service or facade as a dependency in your controller, and it will be automatically resolved along with all *its* dependencies. The same applies for route filter classes, event listeners and more.

	class MyController extends Controller
	{
		protected $dep;
	
		public function __construct(MyDependency $dep)
		{
			$this->dep = $dep;
		}
	}

You can bind classes and objects onto the IoC container via service providers or in app/start.php. Check out the ContainerInterface API documentation for details on how the different methods work and what they do.

## Disadvantages and gotchas

While automatic dependency injection is pretty darn great, there are a few drawbacks compared to manual configuration of services.

The most apparent and hair-tearing one is that if you have a class that have no dependencies, or dependencies that are all instantiable classes, they will be instantiated when you request it whether you've bound it to the IoC container or not.

Usually this is what you want. You may have a repository where something is injected, and you want stateless repositories so you want a new instance to be made every time, so all is fine.

The problem arises when you have a class that you want to be shared across your application, but you've forgotten to bind it or you made a spelling error in the `bind()` call, typoing the class's name. In this case, the class will be injected into all of your classes just fine, but it'll be a new instance each time. Be aware of this as you write applications.