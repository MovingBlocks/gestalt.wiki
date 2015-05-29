# Modules

A module is a package of code and assets that can be loaded at runtime. Each module is uniquely identified by a combination of an id and a version. 

## Module Types

There are three types of modules supported:

### PathModule

PathModules are modules that exist as a directory - this is typically used to support modules under development.  

### ArchiveModule

ArchiveModules are modules that exist as an archive file - either a jar or zip file. This supports distributed modules. It is expected that these modules follow standard jar conventions for class placement.

### ClasspathModule

A ClasspathModule is a special module that represents one or more locations on the classpath - both jars and directories. This is intended to support "built-in" modules that are part of the application itself.

ClasspathModules can be constructed either from a list of classes that are representatives of the libraries to include, or from a list of CodeSources directly:

```java
ClasspathModule module = ClasspathModule.create(metadata, MyClass.class, AnotherClassFromAnotherLibrary.class);

ClasspathModule module = ClasspathModule.create(metadata, MyClass.class.getProtectionDomain().getCodeSource());
```


## Locations and Classpaths

Modules provide a list of locations and classpaths that compose them. Locations are the root files and directories, while classpaths are the code locations within them.


## Module Metadata

Each module has a ModuleMetadata object that provides the id and version, as well as other metadata describing the module. The built-in information is:

* Id - the identifying name of the module. A module id is a Name - a case-insensitive string - so "core", "CORE", and "Core" are all equal Names. 
* Version - the identifying version of the module. Versions are [Semantic Versions](http://semver.org/) composed of three numbers - major, minor and patch - separated by periods. Some examples are ```2.0.0```, ```1.7.3``` and ```4.1.3```. Snapshot versions are also supported with a ```-SNAPSHOT``` suffix.
* DisplayName - the internationalised name of the module suitable for display.
* Description - the internationalised description of the module suitable for display.
* Dependencies - information on what other modules are required by the module.
* RequiredPermissions - any additional permissions that the module requires.

Dependencies is a list of other modules the module requires. Each module is qualified by an id and a range of supported versions - minVersion (inclusive) and maxVersion (exclusive). If not specified, the maxVersion is the next major version increment of the minVersion (so a minVersion of ```1.2.3``` would have a maxVersion of ```2.0.0``` by default).

Snapshot versions count as their version number, so a range of ```1.2.3``` to ```2.0.0``` would include ```1.2.3-SNAPSHOT``` but not ```2.0.0-SNAPSHOT```. A real version ```2.0.0``` is used over a snapshot version.

Dependencies can also be marked as ```Optional```, either true or false defaulting to false. This indicates modules that aren't required, but if present must fall within the provided version range for the module to function.


## Reflections and Reflections Cache

Discovery of classes of interest within a module is supported through the [Reflections Library](https://code.google.com/p/reflections/). Each module has a Reflections fragment, which can later be combined to produce information for a loaded set of modules.

Modules can include a precalculated cache of reflections results as a performance optimisation. This is expected to be in a file called reflections.cache at the root of the module. Code to do this in gradle looks like:

```groovy
Reflections reflections = new ConfigurationBuilder()
                .addUrls(sourceSets.main.output.classesDir.toURI().toURL())
                .setScanners(new TypeAnnotationsScanner(), new SubTypesScanner())
                .build()
reflections.save(sourceSets.main.output.classesDir.toString() + "/reflections.cache")
```


# Loading Modules

## Module Path Scanner

ModulePathScanner is the recommended way of loading modules. By providing the scanner with a [ModuleRegistry](Module Registry) and one or more paths, the scanner will find and load all modules within those paths and register them into the registry.

```java
ModulePathScanner scanner = new ModulePathScanner();
ModuleRegistry registry = new TableModuleRegistry();
scanner.scan(registry, path, additionalPath);
```

By default the ModulePathScanner expects modules to follow these structural conventions, although they can be overridden though the ModuleLoader the path scanner uses:
* Compiled code for PathModules is expected to be under build/classes from the root path of a PathModule.
* Metadata is expected to be in a file called module.info in the root of each module.


## Metadata File Format

Module metadata uses a json format that looks like this:

```json
{
    "id": "Core",
    "version": "1.0.0",
    "author": "Immortius",
    "displayName": {
        "en": "Core"
    },
    "description": {
        "en": "A very important module"
    },
    "dependencies" : [
        {
            "id": "Base",
            "minVersion": "1.0.0",
            "maxVersion": "2.0.0",
            "optional": false
        }
    ]
}
```

This corresponds to the core metadata attributes. If you don't need to support multiple languages, displayName and description can be simplified to

```json
{
    "displayName": "Core",
    "description": "A very important module"
}
```


## Metadata Extensions

It is possible to register extensions to metadata - extra fields that will be read from the metadata files and become available in the ModuleMetadata of Modules. This is done by registering them with a ModuleMetadataReader and creating the ModulePathScanner with this reader:

```java
ModuleMetadataReader metadataReader = new ModuleMetadataReader();
metadataReader.registerExtension("rating", Integer.class);
ModulePathScanner scanner = new ModulePathScanner(new ModuleLoader(metadataReader));
```

Extension data can then be read out using the same identifier as the extension was registered with:

```java
Integer rating = module.getMetadata().getExtension("rating", Integer.class);
```

If the extension uses a more complicated object, a [custom Gson deserializer](https://sites.google.com/site/gson/gson-user-guide#TOC-Custom-Serialization-and-Deserialization) or type adapter can be written and registered with the MetadataReader.