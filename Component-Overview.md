In this chapter I will give an overview of all the components included with the GuiAPI. I will however only give information on how these will work in practise and not how to implement them in code. For this you can either try to create them on your own (most of them are pretty self-explanatory and follow similar implementations) or read the tutorial for the specific Component in which I go over implementation as well as all of the more advanced features of the components.

## StaticComponent

StaticComponents are the easiest as they have no features. They are simply a component that, when clicked, doesn't do anything, meaning that it instantly cancels the interaction. 

Therefore StaticComponents can be used either for decorations like creating a border around important components with different colored glass or for transferring information to the player by it's Title and Description. 

There is however also a different use for StaticComponents you first wouldn't think of as you can add a clickAction with usage of a ClickListener and use a StaticComponent as an easy Button without messing around with Bukkit-Events as using no Bukkit-Events is actually easier in many instances.

## FreeSpaceComponent

Again, the name already describes this component pretty well as a FreeSpaceComponent is used to prevent Components from using the place it is used for. 

The result will be a place in the Gui that will not be populated by any Components. Threw a specific Field you can also specify if this position should be filled by the given FillItem of the Gui or if it should be completely free, even if the Gui should normally would fill empty places with FillItems

## EventComponent

An EventComponent is basically the equivalent to a Button in any normal Gui you would find for normal programs. When clicked, it will call the EventComponentClickedEvent and close the gui (except if you specified it should not close the Gui when clicked through a field in which case it will act like a StaticComponent and simply stay at it's given place)

## MessageComponent