# Module Environment

A module environment is a loaded set of modules that are available for use.

## Creation

A ModuleEnvironment requires the following during creation
* The set of modules that will compose the environment
* A PermissionProviderFactory - typically ModuleSecurityManager - that produces a PermissionProvider specifying the allowed permissions and classes for each module.
* A list of BytecodeInjectors that can alter module code as it is loaded (using [Javassist](http://www.csg.ci.i.u-tokyo.ac.jp/~chiba/javassist/)).
* Optionally the root classloader to base the module classloaders on. If not provided the classloader providing ModuleEnvironment is used.

ModuleEnvironment will create a classloader for every module providing code, chained so that dependencies are earlier in the chain that dependent modules.

## Usage

ModuleEnvironment provides methods for discovering classes of interest from the modules loaded within it

### getSubtypesOf

```java
getSubtypesOf(BaseClass.class);
getSubtypesOf(BaseClass.class, new FromModule(environment, moduleId)); 
```

This method returns all subtypes of a class from the environment. Optionally a Predicate can be provided to filter the results.

### getTypesAnnotatedWith

```java
getTypesAnnotatedWith(Annotation.class);
getTypesAnnotatedWith(Annotation.class, false);
getTypesAnnotatedWith(Annotation.class, new FromModule(environment, moduleId));
getTypesAnnotatedWith(Annotation.class, false, new FromModule(environment, moduleId));
```

This method returns all types marked with an annotation. The annotation must have runtime retention.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface MyAnnotation {
}
```

By default, this will also include types with a parent marked with the annotation. This can be restricted by passing false to the 'includeViaInheritance' parameter. Additionally a predicate can be provided to further filter the result set. 

### getModuleProviding

ModuleEnvironment also provides a method to determine which Module provided a given type, if any

```java
getModuleProviding(SomeClass.class);
```

## Considerations

You should avoid mixing objects from two different ModuleEnvironments - because they have different classloader hierarchies, their types are different and not compatible. For instance, if a module introduces an interface, an object implementing that interface in one ModuleEnvironment cannot be passed to a method on an object from a different ModuleEnvironment - the second ModuleEnvironment has a distinct version of that interface.

Ideally you should ensure that all instances from a ModuleEnvironment are cleaned up when the ModuleEnvironment is closed.

## Cleanup

When you have finished a module environment you should close it - this will close all the classloaders it has created. They will not be disposed until all classes and instances of those classes have been disposed however - so you will need to ensure this occurs. 

```java
environment.close();
```

If you only need an environment for a short period, it can be created as a resource in a try-with-resources.

```java
try (ModuleEnvironment environment = new ModuleEnvironment(modules, securityManager, injectors)) {
   // Do stuff
}
```

You do not need to worry about cleanup if the application is shutting down.