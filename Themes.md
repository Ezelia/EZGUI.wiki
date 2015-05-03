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


# Skin properties

| Skin property     | Type                            | Description  |
| ----------------- |:-------------------------------:| ------------:|
|                   | [Theme image](#ThemeImageType)  | |
|                   |                                 | |
|                   |                                 | |




## <a name="ThemeImageType"></a> Theme image ##


