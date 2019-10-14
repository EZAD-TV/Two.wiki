# Config

```php
// load config files from config/path/, using environment from .env
Two::loadConfig('config/path/', getFromDotEnv());

// use .phpstorm.meta registerArgumentsSet & argumentsSet for auto complete.
// from config/database.php, ['local' => ['password' => 'pass']]
// similar to laravel/lumen, and even RPG::config, but with separate files.
$pass = Two::config('database.local.password');
```

# Services

```php
class TwilioHelper {
  public function __construct($apiKey) {}
}

class BlazeOrderManager {
  public function __construct($apiKey) {}
}

class LambdaCustomized {
  public function __construct() {}
  public function setX($x) {}
}

class MassTexter {
  public function __construct(TwilioHelper $twilio) {}
}

// first configuration is the default
Service::set(TwilioHelper::class, 'ezad', ['apiKey' => 'asdf']);
Service::set(TwilioHelper::class, 'apop', ['apiKey' => '1234']);

// aliasing, maybe easier in vim. could do argument set stuff for phpstorm autocomplete.
Service::alias('twilio_apop', TwilioHelper::class, 'apop');
Service::get('twilio_apop');

$ezad = Service::get(TwilioHelper::class);
$apop = Service::get(TwilioHelper::class, 'apop');

// override param, probably should be used sparingly.
$apop2 = Service::get(TwilioHelper::class, 'apop', ['apiKey' => 'override']);

// change default
Service::setDefault(TwilioHelper::class, 'apop');
$apop = Service::get(TwilioHelper::class);

// only one configuration
Service::set(BlazeOrderManager::class, ['apiKey' => 'asdf']);

// customize with function
Service::set(LambdaCustomized::class, function(LambdaCustomized $instance) {
  $instance->setX(123);
});

// use other services
Service::set(MassTexter::class, 'apop', ['twilio' => TwilioHelper::class]); // apop is default
Service::set(MassTexter::class, 'ezad', ['twilio' => [TwilioHelper::class, 'ezad']]);

// definitions
Service::set(string $class, string $name, [array $parameters], [callable $function]);
Service::set(string $class, array $parameters, [callable $function]);
Service::set(string $class, callable $function);

// if no parameters or customization is necessary, no need to use set. though in this case the class
// should just use static methods anyway.
$numbers = Service::get(NumberHelper::class);

// The Service class deals with single instances. If you need to create a new instance each time,
// use the Factory class, it has all the same functions.

```