**(work in progress)**

EZGUI themes are implemented in JSON format .
they are composed of 
* A configuration section, where all theme specific parameters are defined.
* A default component section : this define a fallback visual aspect of a component.
* Skin sections : each one define the visual aspect of the given skin, if a skin name is the same as a component name, this skin will be applied to the component by default.
 
let's take a look at a theme sample :  

```javascript
{
    "__config__": {
        "name": "kenney",
        "resources": [
            "./kenney-atlas.json",
            "../fonts/desyrel.fnt",
            "../fonts/Skranji-Bold-40.fnt"
        ]
    },
    "default": {
        "bg": "wnd-grey-bg.png",
        "padding" : 2,
        "bgPadding": 6,
        "corner": "wnd-grey-corner.png",
        "line": "wnd-grey-line.png",
        "font": {
            "size": "20px",
            "family": "Arial",
            "color": "black"
        }
    },
    "Window": {
        "bgPadding": 5,
        "bg": "wnd-grey-bg.png",
        "corner": "wnd-grey-corner.png",
        "line": "wnd-grey-line.png"
    }, 
     "Button": {
        "bgPadding": 6,
        "bg": "btn-grey-bg.png",
        "corner": "btn-grey-corner.png",
        "line": "btn-grey-line-t.png"
    },
    "bluebutton": {
        "bgPadding": 6,
        "bg": "btn-blue-bg.png",
        "corner": "btn-blue-corner.png" ,
        "line": "btn-blue-line.png" 
    }
}
```

in the above example we define the theme name and resources in the configuration section.
the default section define some properties.

then we have three skins : Window, Button and bluebutton.
since Window and Button are also the names of EZGUI components, those skins will be used as default Window and Button skins... but the user can explicitly specify the skin he want to use for a given component. 
for example you can declare a Button component and tell EZGUI to use bluebutton as skin instead of the default Button skin.


# Configuration section
The configuration section is a special theme entry named __config__ 
in the current version it's only used to define the theme name and resources
theme resources can be atlases, textures or bitmap fonts, if some resources are defined EZGUI will make sure that they are ready before applying the theme to a component.
if those resources are already loaded by the default Pixi or Phaser loader, you'll not have to declare them here. bu for organization and to make your GUI totally independent from the game, it's recommended to store theme specific resources under the theme folder, and declare them using config resources section.



# Default section

# Skin properties
* **scale* _(number)_ : define the scale of theme images, this allow you to get cross-platform hight quality graphics by using high resolution images for themes and scaling them down.
 
* **padding** _(number)_ : The padding property is used by container components like Window or List, it specify the distance from border from which the children components are cropped. for example if you use a large border in your theme, you don't want the component to apear in top of it, in this case, you need to increase padding value .

* **bg** _([Theme image](#ThemeImageType))_ : the image used to fill the background.

* **corner** _([Theme image](#ThemeImageType))_ : the image used for all corners, the specified image should be the top left corner one, EZGUI will rotate it to get other corners. this property is overriden by corner-* properties.

* **corner-tl** _([Theme image](#ThemeImageType))_ : same as corner, but is specific to top left side.
 

| Skin property     | Type                            | Description  |
| ----------------- |:-------------------------------:| ------------:|
|                   |   | |
|                   |                                 | |
|                   |                                 | |




## <a name="ThemeImageType"></a> Theme image ##


