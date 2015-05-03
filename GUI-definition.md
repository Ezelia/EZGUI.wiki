**(work in progress)**

A GUI is defined with a JSON object.

The definition describe GUI object properties and visual aspect.
it also difine the children components.

GUI properties are of three types : 
 * Common GUI properties : those properties are shared by all EZGUI components, for example : id, position, width, height ...etc
 * Specific component properties : some EZGUI components need special properties, they are only used by the given component, if used with other component they'll be ignored.
 * Theme properties : all properties defined in the theme skin can be overriden, for example if you have a set of buttons and want to use a custom image for one of them (instead of default theme visuals) you can override the image property.


# Common properties
 * **id** _(string)_ : The identifier of the component, should be unique. if defined, it'll give you access to your component throught EZGUI.components namespace. for example if you used 'myButton' as id you can access it throught EZGUI.components.myButton.

* **component** _(string)_ : The name of GUI component, available components are : Window, Layout, List, Button, Label, Slider, Checkbox, Radio, Header ...etc **Note** the component names are case sensitive.

* **skin** _(string)_ : This property allow you to override the default skin of a component, for example, by default, if you define a component as 'Button' in component property, it'll use 'Button' skin by default, if you explicitly specify a skin, it'll be used instead. the skin can be defined in the used theme, or as an override to the theme (see Theme skin override).

* **position** _(coords)_ : This can be a json object defining x and y coords, or a string defining relative positions, examples of valid values : {x:10, y:-20}, {x:0, y:20}, 'center', 'top left', 'bottom right', 'bottom center', 'center right'

* **width** _(number)_ : the GUI element width
 
* **height** _(number)_ : the GUI element height


# Specific component properties

## Window component


## List component

## Button component

## Checkbox component

## Radio component

## Slider component

