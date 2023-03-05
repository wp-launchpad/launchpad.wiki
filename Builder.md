## How to use the CLI
To use the CLI from Rocket launcher, you just need to execute the file `bin/builder`.

If you execute without any argument it will display a help message.

## Commands available
With this commandline the following command are available:

- `initialize`: Initialize the project.
- `subscriber`: Generate a subscriber file and attach it to the project.
- `provider`: Generate a service provider file and attach it to the project.
- `test`: Generate a test file.
- `table`: Generate files for adding a new table to the project.
- `fixture`: Generate a fixture file and attach it to the project.

### Initialize
To initialize the project.
It is possible to run that command only one time it is removed right after.

On the command the following options are available:
| Option        | Short option | Value              | Default | Description                                                                 |
|:-------------:|:------------:|:------------------:|:--------|:---------------------------------------------------------------------------:|
| name          |     n        | your name          | false   | Name from the plugin                                                        |
| description   |     d        | your description   | false   | Description from the plugin                                                 |
| author        |     a        | the author         | false   | Author from the plugin                                                      |
| url           |     u        | the url            | false   | URL from the plugin                                                         |
| php           |     p        | PHP version        | false   | Minimal PHP version to make the plugin running                              |
| wp            |     w        | WP version         | false   | Minimal WordPress version to make the plugin running                        |


### Subscriber
To create a subscriber run the following command: `subscriber Namespace/MyClass`.

On the subscriber command the following options are available:
| Option | Short option | Value   | Short value | Default | Description                                                       |
|:------:|:------------:|:-------:|:-----------:|:--------|:-----------------------------------------------------------------:|
| type   |     t        | common  | c           | true    | Common subscriber that load on both administration view and front |
| type   |     t        | admin   | a           | false   | Common subscriber that load only on administration view           |
| type   |     t        | front   | f           | false   | Common subscriber that load only on front                         |

### Provider
To create a service provider run the following command: `provider Namespace/MyClass`.

### Test
To create tests matching all public functions from a class run the following command: `test Namespace/MyClass`.

To create tests matching a single function from a class run the following commad: `test Namespace/MyClass::my_method`.

On the test command the following options are available:
| Option     | Short option | Value         | Short value    | Default | Description                                                       |
|:----------:|:------------:|:-------------:|:--------------:|:--------|:-----------------------------------------------------------------:|
| type       |     t        | both          | b              | true    | Create both unit and integration tests                            |
| type       |     t        | unit          | u              | false   | Create unit tests                                                 |
| type       |     t        | integration   | i              | false   | Create integration tests                                          |
| group      |     g        | your value    | your value     | false   | Add a group to tests                                              |
| expected   |     e        | present       | p              | false   | Force the expected parameter on tests                             |
| expected   |     e        | absent        | a              | false   | Force the expected parameter to be absent on tests                |
| scenarios  |     s        | value1,value2 | value1,value2  | false   | Add scenarios to the fixtures from the tests                      |
| external   |     x        | your value    | your value     | false   | Add external run for integration tests                            |

### Table
To create a service provider run the following command: `table my_table Mynamespace`.

### Fixture
To create a service provider run the following command: `fixture MyClass`.

## Extend the CLI
It is possible to develop your own commands and add them to the Rocket launcher CLI.

For that you need to create a ServiceProvider and make it implements `RocketLauncherBuilder\ServiceProviders\ServiceProviderInterface`.

Your ServiceProvider will also to take 3 arguments for its constructor:
- `RocketLauncherBuilder\Entities\Configurations $configs`: Configurations from the project.
- `League\Flysystem\Filesystem $filesystem`: Filesystem initialized with as root the Rocket launcher's root folder.
- `string $app_dir`: Folder where templates are in the main CLI package.

Then you will have to create a class for your actual command extending `RocketLauncherBuilder\Commands\Command`.

You will be then able to link the commmand to the provider this way:
```php
 /**
     * Attach commands from the service provider to the cli.
     *
     * @param App $app cli.
     *
     * @return App
     */
    public function attach_commands(App $app): App
    {
        $app->add(new MyCommand());
        return $app;
    }
```

Finally you can link the provider to the CLI by adding it this way in the `bin/builder` file:
```php
#!/usr/bin/php
<?php

use RocketLauncherBuilder\AppBuilder;

require_once __DIR__ . '/../vendor/autoload.php';

AppBuilder::init(__DIR__ . '/../', [
        MyServiceProvider::class,
]);
```