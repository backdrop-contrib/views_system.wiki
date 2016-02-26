
# Views System

Extends the Views module and provides additional fields, filter criteria, and sort criteria for Modules/Themes/Theme engines.

It includes the following features:


### Fields

- **System: Bootstrap**  
  Boolean indicating whether this module is loaded during Backdrop's early bootstrapping phase (e.g. even before the page cache is consulted).

- **System: Info**  
  A serialized array containing information from the module's .info file; keys can include name, description, package, version, core, dependencies, and php.

- **System: Owner**  
  A theme's 'parent'. Can be either a theme or an engine.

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

- **System: Bootstrap**  
  Boolean indicating whether this module is loaded during Backdrop's early bootstrapping phase (e.g. even before the page cache is consulted).

- **System: Owner**  
  A theme's 'parent'. Can be either a theme or an engine.

- **System: Weight**  
  The order in which this module's hooks should be invoked relative to other modules. Equal-weighted modules are ordered by name.
