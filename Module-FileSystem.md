# Module FileSystem

Each module has a virtual file system that can be used discover and access the files within it. This file system is a ```java.nio.file.FileSystem``` and so is broadly compatible file streams and readers.

## Obtaining

The file system for a module can be obtained with ```Module::getFileSystem()```.

## Module Path Structure

The root of a module is based at the root directory of the module for the directory modules, or the root of the archive for archive modules. Otherwise the file structure is the same as the contents of the directories/archives involved.

## WatchService

The Module FileSystem fully supports the use of a WatchService to detect changes to the contents of the module at runtime - but only for directory modules. For archive modules a WatchService can still be set up without error, but no changes will be detected.
