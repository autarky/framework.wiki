Autarky provides a pretty bare minimum of what is needed to get you going with PHP development. You, the user, are meant to provide most of the meat for it.

## Adding functionality

As an example, let's say you want to use Eloquent in your application. The recommended course of action here is to write your own service provider, in which you share an instance of Illuminate\Database\Capsule\Manager.

An official example on how to implement it can be found here: https://github.com/illuminate/database#usage-instructions

All we need to do is wrap it in a share() call inside the service provider's register() method, like this:

	use Illuminate\Database\Capsule\Manager;
	
	$this->app->share('Illuminate\Database\Capsule\Manager', function() {
		$capsule = new Capsule;
		$capsule->addConnection([...]);
		return $capsule;
	});

If we want Eloquent to be available we also need to run a special method. We do this by adding a config() callback:

	$this->app->config(function($app) {
		$this->app->resolve('Illuminate\Database\Capsule\Manager')
			->bootEloquent();
	});

## Replacing functionality

You might also want to replace core components of the framework. Most of them are registered by service providers, so you can simply remove the service provider from your app/config/app.php and replace it with your own. Just make sure you implement the interface of the service you are replacing - for example, if you want to use a different templating engine, it or your wrapper needs to implement `Autarky\Templating\TemplatingEngineInterface`.
