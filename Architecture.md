## General
The first when understanding the architecture of a project is to get the general overview of the project and it's purposes.

Unlike most of WordPress plugin if you search inside Rocket launcher code base you won't be able to find a lot of references to `add_action` or `add_filter` methods which are normally an institution in Wordpress plugins.

This is due to the Subscriber based Architecture of the project instead of adding this function of each piece of our code and have mock it back afterwards during tests, we centralised it in one place and automatically add it.

That why most pieces of logic inside the plugin finish by a subscriber.

## Subscriber loading

To load theses subscribers and to allow us to have IOC we are using league container that is loading inside the `inc/plugin.php` file.

Inside this class we registers all Services providers from the app that provides any class that are present inside the plugin.

With this service providers we will then load needed subscribers depending of the context.

For that we will check if we are in a administrator context and do the following:

- We will first we will load common Subscribers that are supposed to be loaded in any scenario.
- Then we will check if we are inside the frontend mode if it is the case then we will load Subscribers from the front-end.
- Then we will check if we are inside the admin mode if it is the case then we will load Subscribers from the admin.

## Service providers structure 
Each section from the project have it's own service provider.

They are like the pillar sections are build around as they are the link to the container which links classes together.
Theses service providers are structured in 3 parts:
- A declarative part where the service provider declares which IDs (classes) he is providing.
- A part for subscribers where the service providers declares subscribers and their type.
- A part to load and link classes together.

### IDs declaration
To declare which classes it will provide to the application each provider has to define its `declares` method.

It is returning an array containing all IDs the provider wants to share:
```php
public function declares(): array {
   return [
      'my_id_1',
      'my_id_2',
   ];
}
``` 

### Subscriber declaration
To declare which subscriber it will provider to the application each provider can use 3 methods returning ids from the subscribers from that type:
- `get_common_subscribers`: Returns the ids of common subscribers.
```php
public function get_common_subscribers(): array {
   return [
      'my_id_1',
      'my_id_2',
   ];
}
``` 
- `get_front_subscribers`: Returns the ids of front subscribers.
```php
public function get_front_subscribers(): array {
   return [
      'my_id_1',
      'my_id_2',
   ];
}
``` 
- `get_admin_subscribers`: Returns the ids of admin subscribers.
```php
public function get_admin_subscribers(): array {
   return [
      'my_id_1',
      'my_id_2',
   ];
}
``` 

If a class is declared as a subscriber of any type it doesn't have to be declared in `declares` but declaring it won't create an error either.

### Classes loading
To load class each provider can use the method `register` and register classes inside it.

To register a class each provider use the instance of the container provided by the method `getContainer` and then call the method `add` from the container to add it:
```php
/**
 * Registers items with the container
 *
 * @return void
 */
public function register() {
   $this->getContainer()->add( 'my_id', MyClass::class );
}
```
To pass arguments to the constructor of a class we are registering we can use the `addArgument` method coupled with the method `get` from the container that will allow us to get a class or a value already registered to the container:
```php
public function register() {
   $this->getContainer()->add( 'my_id', MyClass::class );
   $this->getContainer()->add( 'my_id_2', MyClassTwo::class )
      ->addArgument($this->getContainer()->get('my_id'));
}
```

It is also possible to use IDs from other providers as long as you declared them in the `declares` method from that other provider.