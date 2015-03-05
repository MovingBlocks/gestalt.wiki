# Module Sandboxing

gestalt-module loads module code within a sandbox, restricting its access to only approved classes, packages and permissions. This is intended to provide a layer of protection for users running downloaded modules, particularly modules automatically downloaded when connecting to a server.

This system should be used to prevent modules gaining uncontrolled access to a user's filesystem, network or other resources that need to be protected. It does not inherently protect against modules that may crash the application or starve it of resource - a module could still infinitely loop consuming memory until the application dies.

## ModuleSecurityManager

ModuleSecurityManager is the heart of the sandbox. It ensures that
* Modules have restricted permissions
* Modules are restricted to a set of approved classes

All modules have access to a base permission set, and may request access to additional permission sets. The base permission set can be accessed by:

```java
securityManager.getBasePermissionSet();
```

while additional permission sets can be created

```java
securityManager.addPermissionSet("io", new PermissionSet());
```

and accessed by:

```java
securityManager.getPermissionSet("io");
```

When a module is loaded in a ModuleEnvironment it is automatically given access to any additional permissions it requires - it is up to the application to check these permissions and enforce any user acknowledgement or other checks before this point.

### Permissions

The module security manager can be set as Java's security manager to restrict permissions that can be triggered from module code. 

```java
ModuleSecurityManager securityManager = new ModuleSecurityManager();
System.setSecurityManager(moduleSecurityManager);
```

By default modules have no permissions. You can grant permissions by class or by representative instance:

```java
securityManager.getBasePermissionSet().grantPermission(ReflectPermission.class);
securityManager.getBasePermissionSet().grantPermission(new RuntimePermission("eat.waffles")); 
```

Not that granting permissions requires the ```ModuleSecurityPermission.UPDATE_ALLOWED_PERMISSIONS``` permission.

Sometimes you have some code that is part of the API that requires a permission that modules are not generally allowed, but is fine if they trigger the permission check through this code - for instance, loading a saved game through a controlled method. There are a few ways to handle this. The best way is to use Java's ```AccessController.doPrivileged()``` method (see [AccessController Javadoc](http://docs.oracle.com/javase/7/docs/api/java/security/AccessController.html)). This allows you to run a section of code with the privilege of the declaring class, rather than the caller.

```java
InputStream stream = AccessController.doPrivileged(new PrivilegedExceptionAction<InputStream>() {
    @Override
    public InputStream run() {
        return url.openStream();
    }
});
```

This may not always be possible, especially when using libraries that were not written with security in mind. In these cases ModuleSecurityManager provides the ability to grant permissions to specific packages or classes:

```java
securityManager.grantPermission("com.google.gson", ReflectPermission.class);
securityManager.grantPermission(GsonBuilder.class, ReflectPermission.class);
```

After installing the ModuleSecurityManager it will restrict permissions for all code - not just module code. You can install the ModuleSecurityPolicy to disable permission checks for non-module code.

```java
Policy.setPolicy(new ModuleSecurityPolicy());
```

### Class Access

Module Security Manager works with the ModuleClassloader to restrict modules to only access classes and packages that have been explicitly whitelisted for module use.

The api classes and packages can be set explicitly like so:

```java
moduleSecurityManager.getBasePermissionSet().addAPIClass(List.class);
moduleSecurityManager.getBasePermissionSet().addAPIPackage("java.lang");
```

Note that adding a package does not add subpackages.

gestalt-module also introduces an API annotation, that can be used to mark classes and packages as API:

```java
@API
public interface MyPublicInterface {
}
```

For packages, use package-info.java
```java
@API
package com.example.package;

import org.terasology.module.sandbox.API;
```

Then you can use the APIScanner to add all the API annotated classes and packages from a classpath module:

```java
new APIScanner(securityManager).scan(buildModuleRegistry());
```

If you wish an class to be available through an extension permission set, this can be listed in the annotation:

```java
@API(permissionSet = {"io", "network"})
public interface MyPublicInterface {
}
```
The API scanner will automatically created the necessary permission sets.

### Common API classes and packages

Here is a brief list of some common classes and packages to make available to modules

```java
// The java compiler will inline calls to members of this package for constructions 
// (possibly should limit down to specific classes in this package)
moduleSecurityManager.addAPIPackage("sun.reflect");

// These are all core Java types and static helper classes
moduleSecurityManager.addAPIPackage("java.lang");
moduleSecurityManager.addAPIPackage("java.lang.ref");
moduleSecurityManager.addAPIPackage("java.math");
moduleSecurityManager.addAPIPackage("java.util");
moduleSecurityManager.addAPIPackage("java.util.regex");

// A couple of exception you might throw from API code
moduleSecurityManager.addAPIClass(IOException.class);
moduleSecurityManager.addAPIClass(InvocationTargetException.class);

// If you use yourkit for profiling, classes from this package will be accessed from module code while profiling
moduleSecurityManager.addAPIPackage("com.yourkit.runtime");
```

## Turning Security Off

gestalt-module is designed to force you to make security decisions, and with a default-secure approach - you must provide ModuleEnvironments with an PermissionProviderFactory, and the ModuleSecurityManager uses a whitelist rather than blacklist approach.

If you are not using gestalt-module to support runtime modding and thus do not require sandboxing, you may instead:
1. Create an PermissionProviderFactory implementation that produces PermissionProviders that allows everything.
2. Do not install the ModuleSecurityModule or ModuleSecurityPolicy.