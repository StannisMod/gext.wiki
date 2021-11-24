GUI Engine makes no sense without components.

As stated earlier, components should be built using Builders, which are descendants of `ComponentBuilder`. To build a component you should get nesessary builder, set all you need and build component. But what can you set? What functionality each component provide? 
You can see a short entry for everything that exists in GExt in the list below.

_Note:_ you can set position and size to any component.
Builder syntax is:
```java
component = Graphics.<component_name>
    ...
    .size(...)
    .placeAt(...)
    .build();
```

## GLabel

Just a plain single-line text on the screen. 

Additionally: color, custom font renderer, text scale, is string should be centered.

## GButton

Represents clickable button. Action and label can be attached.

## GRadioButton

// TODO

## GImage

// TODO

## GBackground

// TODO

## GCheckBox

// TODO

## GProgressBar

// TODO

## GTextPanel

// TODO

## GTextBox

// TODO

# Controls

## GScroll*

// TODO

## GSelector

// TODO
