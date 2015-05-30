gestalt-asset-core is a library providing a framework for managing assets - identified resources that can be loaded from file or procedurally generated at runtime, such as textures, sounds and models.

Major features include:

* All assets identified by urns that allow for ease of serialization.
* Leverages gestalt-module to discover and load assets from runtime selected modules. Includes support for asset overrides, deltas and redirects.
* Powerful support for procedurally generated assets, either directly created or by registering a producer.
* Automatic reload of assets as they change on disk.
* Thread safe asset management (assets must also be thread safe to leverage this)