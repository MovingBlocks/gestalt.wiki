## Overview

gestalt-module is a library providing support for "modules" of assets and code. These can be embedded as part of the application, or discovered and loaded at runtime. This, together with a dependency resolution system, provides core support for mods and extensions.

Extension modules are also sandboxed, providing a layer of security that prevents modules from loading and accessing arbitrary classes. This is intended to help protect users from modules they may download by allowing the game to specify what should be available to them. A typical scenario would be preventing mods from directly using IO classes, which may allow them to delete a user's files.  The sandbox includes support for permission sets, where modules may request access to additional sets of classes - a module may request access to IO classes, which should be relayed to users for approval.

## Contents

[[Quick Start|Gestalt Module Quick Start]]

[[Introduction|Gestalt Module Introduction]]

[[Modules|Modules]]

[[Module Registry|Module Registry]]

[[Dependency Resolution|Dependency Resolution]]

[[Module Environment|Module Environment]]

[[Module FileSystem|Module FileSystem]]

[[Module Sandboxing|Module Sandboxing]]