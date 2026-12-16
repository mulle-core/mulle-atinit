### 0.3.4


* Skip dependency library resolution when `LINK_PHASE` is off, since dependency
  libraries do not exist yet in a parallel multi-phase craft and `find_library()`
  would abort the configure with "LIBRARY was not found"
* Clear `LIBRARY_COMPILE_TARGET` and `LIBRARY_LINK_TARGET` for header-only
  (INTERFACE) libraries so callers can detect them and skip `target_*()`
  personalization that would otherwise fail on an unbuilt target





* Point mulle-sde references to https://mulle-sde.github.io/
* Rename the "Legacy Installation" section to "Manual Installation"


* point mulle-sde references to the new homepage https://mulle-sde.github.io/
* rename the "Legacy Installation" section to "Manual Installation"

### 0.3.3


* Skip dependency library resolution when `LINK_PHASE` is off, since dependency
  libraries do not exist yet in a parallel multi-phase craft and `find_library()`
  would abort the configure with "LIBRARY was not found"
* Clear `LIBRARY_COMPILE_TARGET` and `LIBRARY_LINK_TARGET` for header-only
  (INTERFACE) libraries so callers can detect them and skip `target_*()`
  personalization that would otherwise fail on an unbuilt target





* Point mulle-sde references to https://mulle-sde.github.io/
* Rename the "Legacy Installation" section to "Manual Installation"


* point mulle-sde references to the new homepage https://mulle-sde.github.io/
* rename the "Legacy Installation" section to "Manual Installation"

### 0.3.2






* README now includes Documentation & Guides section with API summary link

### 0.3.1

Various small improvements
