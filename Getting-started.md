So, let's go.

_Note: In this tutorial I will explain how to deal with existing adapters, which are Minecraft Forge adapters. Dealing with your own adapters can be different._

_The '(!!)' mark is placed near the most important thoughts(such as key features or most common mistakes)_

# Chapter 1. GUI class

Firstly, we need main class. Built-in adapters provides three classes for it: `ExtendedGui`, `ExtendedGuiScreen` and `ExtendedGuiContainer`, which are adapters to `Gui`, `GuiScreen` and `GuiContainer` respectively. It contains some additional methods to interact with GuiLib,  I should see at `ExtendedGuiScreen`, using others should be the same.
```java
public class GuiTest extends ExtendedGuiScreen {

    @Override
    public void initLayout() {
        // here we start building structure
    }
}
```

# Chapter 2. Constructing components

GuiLib provides builders as the easiest solution to control GUI content. Class `Graphics` contains static methods to provide builders. It's designed to make simplest syntax with high customization. 

For example, this code constructs plain label:
```java
Graphics.label()
  .text("Hello, world")   // label should be rendered as text "Hello world"
  .placeAt(50, 50)        // and it should be placed at (50, 50), counted from parent (!!)
  .build()
```
Label's builder contains additional methods for extended properties. It seems you can(not always!) find them in this wiki in component-overview section. All actual information about builders and features provided by components should be in javadoc. This wiki contains general overview information and, of course, updated later than code. 

# Chapter 3. Let's compose!


# Chapter 4. Creating new component

// TODO

# Chapter 5. Creating root layout

// TODO

# Chapter 6. Writing an adapter

// TODO

# Chapter 7. Context menu

// TODO