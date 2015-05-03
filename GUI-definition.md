**(work in progress)**

A GUI is defined with a JSON object.

The definition describe GUI object properties and visual aspect.
it also difine the children components.

GUI properties are of three types : 
 * Common GUI properties : those properties are shared by all EZGUI components, for example : id, position, width, height ...etc
 * Specific component properties : some EZGUI components need special properties, they are only used by the given component, if used with other component they'll be ignored.
 * Theme properties : all properties defined in the theme skin can be overriden, for example if you have a set of buttons and want to use a custom image for one of them (instead of default theme visuals) you can override the image property.


