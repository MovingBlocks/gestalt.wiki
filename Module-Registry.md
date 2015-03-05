## Module Registry

The ModuleRegistry is a collection specifically for Modules that provides some specific methods for discovering modules.

TableModuleRegistry is the implementation, built on Guava's Table class.

```java
ModuleRegistry registry = new TableModuleRegistry();
```

Besides all the standard Collection methods, Module Registry provides:

* Find all versions of a Module by id

```java
registry.getModuleVersions(id);
```

* Find the latest version of a Module by id

```java
registry.getLatestModuleVersion(id);
```

* Retrieve a module by id and version

```java
registry.getModule(id, version);
```

* Retrieve a set of all unique module ids

```java
registry.getModuleIds();
```
