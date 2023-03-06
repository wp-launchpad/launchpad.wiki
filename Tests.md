## Tests
This boilerplate offers an architecture that makes testing your code simple and time efficient.

For every test you will be able to fast generate new test cases with the fixtures. You will be also able to mock unit tests quickly using Mockery and Brain Monkey. 
Finally, the subscriber architecture will make it easier for you to create integration tests for your code.

Concerning tests themselves, tests for the boilerplate are divided in 3 parts:

- Fixtures: Theses are assets and scenarios for your tests.
- Unit tests: Theses tests are here to make sure a class is working properly.
- Integration tests: Theses tests are here to make sure the plugin is working properly when loaded.

## Creating a simple unit test

First we we will how to create a simple testing class testing a method.

For that first we will have to create a file from the name of the method inside the `tests/Unit/inc` folder and following the namespace from the class the method belongs to.

Example if we want to test the method `my_method` from the class `RocketLauncher\Engine\MyNamespace\MyClass` , we will create the file `myMethod.php` in the folder `tests/Unit/inc/Engine/MyNamespace/MyClass`.

### Creating the class

Inside that class we will have then to add the following content:

- The namespace from your test that follows the path from your class in our example it is `RocketLauncher\Tests\Unit\inc\Engine\MyNamespace\MyClass`.
- The definition from the class with the following name Test_ followed by the name of the method, for your example will be `Test_MyMethod`.
- That class should be extending `RocketLauncher\Tests\Unit\TestCase`.
- Finally that class should contain a public method starting by `test` and that describe the usage from  the test in your case it will be `testReturnAsExpected` .

```php
namespace RocketLauncher\Tests\Unit\inc\Engine\MyNamespace\MyClass;

use RocketLauncher\Tests\Unit\TestCase;

class Test_MyMethod extends TestCase {

   public function testReturnAsExpected() {

   }

}
```