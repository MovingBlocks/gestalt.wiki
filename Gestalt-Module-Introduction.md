## What is gestalt-module

gestalt-module is a library providing support for modules - libraries that can be discovered and loaded/unloaded at runtime. This is intended to provide support for asset packages and modding for games, although it may have more general usage.

Major features include:
* Discover available modules.
* Metadata for describing modules.
* Ability to resolve compatible sets of modules out of a variety of versions.
* Secure sandboxing of module code, restricting available classes, packages and permissions.
* Support for optional sets of additional permissions that modules can request.
* Discovery of classes of interest within modules.
* Access files in a module through Java 7's nio FileSystem.
