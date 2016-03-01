
# Views System

Extends the Views module and provides additional fields, filter criteria, and sort criteria for Modules/Themes/Theme engines.

It includes the following features:


### Fields

- **System: Backdrop core**  
  Boolean indicating whether this module or theme is part of Backdrop core.

- **System: Bootstrap**  
  Boolean indicating whether this module is loaded during Backdrop's early bootstrapping phase (e.g. even before the page cache is consulted).

- **System: Description**  
  The brief description of the module or theme.

- **System: Hidden**  
  Boolean indicating whether this module or theme is hidden.

- **System: Info**  
  A serialized array containing information from the module's .info file; keys can include name, description, package, version, core, dependencies, and php.

- **System: Modification time**  
  The info file modification time of the module or theme.

- **System: Name**  
  The human readable name of the module or theme.

- **System: Owner**  
  A theme's 'parent'. Can be either a theme or an engine.

- **System: Package**  
  The name of the package the module belongs to.

- **System: PHP**  
  The minimum PHP version that the module or theme requires.

- **System: Project**  
  The name of the project the module or themes belongs to.

- **System: Timestamp**  
  The release date of the module or theme.

- **System: Version**  
  The version of the module or theme.

- **System: Weight**  
  The order in which this module's hooks should be invoked relative to other modules. Equal-weighted modules are ordered by name.


### Filter criteria

- **System: Backdrop core**  
  Boolean indicating whether this module or theme is part of Backdrop core.

- **System: Bootstrap**  
  Boolean indicating whether this module is loaded during Backdrop's early bootstrapping phase (e.g. even before the page cache is consulted).

- **System: Hidden**  
  Boolean indicating whether this module or theme is hidden.

- **System: Info**  
  A serialized array containing information from the module's .info file; keys can include name, description, package, version, core, dependencies, and php.

- **System: Owner**  
  A theme's 'parent'. Can be either a theme or an engine.

- **System: Weight**  
  The order in which this module's hooks should be invoked relative to other modules. Equal-weighted modules are ordered by name.


### Sort criteria

- **System: Backdrop core**  
  Boolean indicating whether this module or theme is part of Backdrop core.

- **System: Bootstrap**  
  Boolean indicating whether this module is loaded during Backdrop's early bootstrapping phase (e.g. even before the page cache is consulted).

- **System: Hidden**  
  Boolean indicating whether this module or theme is hidden.

- **System: Modification time**  
  The info file modification time of the module or theme.

- **System: Name**  
  The human readable name of the module or theme.

- **System: Owner**  
  A theme's 'parent'. Can be either a theme or an engine.

- **System: Package**  
  The name of the package the module belongs to.

- **System: Project**  
  The name of the project the module or themes belongs to.

- **System: Timestamp**  
  The release date of the module or theme.

- **System: Weight**  
  The order in which this module's hooks should be invoked relative to other modules. Equal-weighted modules are ordered by name.
