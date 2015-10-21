**(work in progress)**

A GUI is defined with a JSON object.

The definition describes GUI object properties and visual aspect. It also defines the children components.

GUI properties are of three types:

 * Common GUI properties : those properties are shared by all EZGUI components, for example : id, position, width, height ...etc
 * Specific component properties : some EZGUI components need special properties, they are only used by the given component, if used with other component they'll be ignored.
 * Theme properties : all properties defined in the theme skin can be overridden, for example if you have a set of buttons and want to use a custom image for one of them (instead of default theme visuals) you can override the image property.


# Common properties
 * **id** _(string)_ : The identifier of the component, should be unique. If defined, it'll give you access to your component through EZGUI.components namespace. For example, if you use 'myButton' as id you can access it through EZGUI.components.myButton.

* **component** _(string)_ : The name of GUI component, available components are: Window, Layout, List, Button, Label, Slider, Checkbox, Radio, Header ...etc **Note** the component names are case sensitive.

* **draggable** _(boolean)_ : If true the component will be draggable, **note** that each component can define its own drag behaviour, this will only tell the component that drag feature is enabled.

* **skin** _(string)_ : This property allow you to override the default skin of a component, for example, by default, if you define a component as 'Button' in component property, it'll use 'Button' skin by default, if you explicitly specify a skin, it'll be used instead. The skin can be defined in the used theme, or as an override to the theme (see Theme skin override).

* **position** _(coords)_ : This can be a json object defining x and y coords, or a string defining relative positions, examples of valid values : {x:10, y:-20}, {x:0, y:20}, 'center', 'top left', 'bottom right', 'bottom center', 'center right'.

* **z** _(number)_ : this is the equivalent of z-index in CSS, it's mainly used to correctly detect the GUI events in some situations. for example if you have a transparent (or partially masked) GUI component on top of a visible GUI component, the transparent component will still catch the event. To prevent this you can force the event priority by giving a higher z index.

* **width** _(number)_ : the GUI element width.
 
* **height** _(number)_ : the GUI element height.

* **padding** _(number)_ : spacing.


# Specific component properties

## Window component

* **layout** _(array of two values)_ : this property define the grid layout of the component, a layout of [2, 3] tell the component to place children in a grid of 2 horizontal elements by 3 vertical elements.
* **children** _(array of components)_ : each child is a json component definition, they are placed according to the specified layout.  
* **header** _(json component definition)_ : if specified, the window will have a header with the properties defined here, if the Window is draggable, it'll become draggable only from the header.

## Layout component
Nothing

## Header component
Nothing

## List component
* **dragX** _(boolean)_ : if false, the list children will scroll vertically.
* **dragY** _(boolean)_ : if false, the list children will scroll horizontally.
* **layout** _(array of two values)_ : same as Window layout property.
* **children** _(array of components)_ :same as Window children property.

## Button component

## Checkbox component
* **checked** _(boolean)_ : set checked status of the checkbox.

## Radio component
* **group** _(string or number)_ : define the group name of the radio button, within a given group, only one radio can be checked.
* **checked** _(boolean)_ : same as Checkbox checked property but with the group constraint.

## Slider component
* **slide** _(json component definition)_ : define the slide element.

## Input component
* **text** _(string)_ : set the default text to be populated in the input field.