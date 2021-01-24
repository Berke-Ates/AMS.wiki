# ModMan

The ModMan (Module Manager) is the only class that is not modular. It's used to load modules, check dependencies, check for a valid config file etc. It is a purely static class.

## `ModMan::check($mod, $verbose = false)`

> `$mod::String` The name of the module (= folder name)  
`$verbose::Boolean` Logs errors in js if true  
`$return::Boolean` True if module passes the check

This function checks if the named module is loadable. That means is checks if:
* The module exists in the "modules" folder
* The module has a valid "config.json"
* The "config.json" states the entry (which file in the the module folder to include)
* The "config.json" states if the module is enabled or not

Note that this does not check the validity of the entry file.

## `ModMan::checkDeps($mod, $verbose = false)`

> `$mod::String` The name of the module (= folder name)  
`$verbose::Boolean` Logs errors in js if true  
`$return::Boolean` True if all dependencies loadable and enabled

This function checks all the dependencies stated in the config. It checks if all the dependencies are valid (with `check($mod)`) and enabled. If no dependencies are stated in the config this returns true.

## `ModMan::load($mod)`

> `$mod::String` The name of the module (= folder name)  

Simply includes the module.

## `ModMan::getConfig($mod)`

> `$mod::String` The name of the module (= folder name)  
`$return::JSON Object` The decoded JSON object to access the fields 

Simply returns the config object of the module.

## `ModMan::getRoot($mod)`

> `$mod::String` The name of the module (= folder name)  
`$return::String` The path to the root folder of the module

Simply returns the path to the root folder of the module.

## `ModMan::addInit($class)`
> `$class::Class` The class to call init on

Adds the provided class to the init queue. Useful if the module's init code depends on other modules being loaded already (removes race condition).

## `ModMan::init()`

Calls `init()` on all the classes in the init queue. Make sure that added classes have a static `init()` function.