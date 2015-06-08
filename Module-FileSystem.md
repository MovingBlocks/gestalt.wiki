# Module FileSystem

Each module environment has a virtual file system that can be used discover and access the files within it. This file system is a ```java.nio.file.FileSystem``` and so is broadly compatible file streams and readers.

## Obtaining

The file system for a module can be obtained with ```ModuleEnvironment::getFileSystem()```.

## Module Path Structure

Each module is a root directory in the file system, with the path ```/ModuleName```. Subpaths of a module have the same file structure as the contents of the directories/archives involved.

Strictly speaking ModulePaths are case-sensitive, although they may behave in a case-insensitive manner depending on the underlying file structures.

Also note that ```/``` is not considered a valid path, and you cannot iterate from it. If you wish to iterate over all modules you should use ```FileSystem::getRootDirectories()```.

## WatchService

The Module FileSystem fully supports the use of a WatchService to detect changes to the contents of the module at runtime - but only the parts of modules in directories (not in archives). For archive modules a WatchService can still be set up without error, but no changes will be detected.
