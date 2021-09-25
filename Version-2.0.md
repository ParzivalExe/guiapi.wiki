# Version 2.0

Version 2.0 of GuiAPI has a completely new way to create all your Guis: **Through XML!**

This process makes creating a Gui even easier, testing them even more convenient and makes code way more readable because Logic and UI are now separated into different files.

---

In addition to this, the whole GuiAPI-Code has been **rewritten in Kotlin**, removing many of the edges that previously could lead to unwanted results. Through Kotlin itself, the code is now much more modern and compact **BUT** compatibility with Java has of course been kept for all the developers who have already and/or will in the future still use this API for their Java-Code

## XML-Code

You can now use only XML for defining a GUI and must then only use two functions to open it for the player: `Gui.createGuiFromProjectFile(…).openGui(player)` 

All the XML-Code for Guis is stored in files of the type `*.mgui` which stands for _MinecraftGui_. This file can be stored inside the project itself or outside in any other file. You can even change the FileType if you really want to. If you want to learn how to write Guis based on XML, [here](Guis from XML) is explained how to create a Gui and populate it with all available components only using XML. You can even transform your own components to support XML within a few minutes and without changing any significant code by following [this](Create XML-Supported Components) tutorial.

Once you have learned how to create Guis based on XML and have converted your own components to support XML you can enjoy many advantages:

1. It is simply **easier to write Guis in XML** because you can already imagine how the final Gui will look like by just looking at the code
2. Your **code is much more organized**. Now your code for the UI is inside a separate file from your Logic-Code
3. The XML files are loaded every time you want to open the Gui making it much easier to **see changes straight away**. As long as the .mgui-File is located outside your project (the GuiAPI already provides a folder for simple testing), you can simply save the file after changes and these changes will automatically apply to the Gui the next time it is loaded. **NO recompiling** of the plugin, **NO Server-Reloads**

As you can see, there are lots of benefits for chaining your Gui-Creation to XML. The only scenario in which Guis based on XML-Code doesn't work is for Guis that are dynamically created based on runtime-data as there is no option yet to fill runtime-data into properties defined in XML. It is however possible to create the basic Gui in XML first and then edit it in code later. If everything in your Gui is based on RuntimeData it is of course also possible to create your Gui entirely in Java or Kotlin-Code as it was before.

## Code-Overhaul

The Code-Overhaul has changed most of the critical systems behind the GuiAPI to be much more thought-out and fool-prove. The most noticable improvements are in:

1. **Changes to Component- and Gui-Tracking** making it much more reliable. This helps with ensuring that no Component is finalized before it should be because after finalizing a component, it will not work but behave like an ordinary item again. At the same time, it also helps with preventing an input of one player to trigger the components of another player and finalizing Components the moment they aren't needed anymore, saving precious memory
2. **Changes to Events** by introduction the methods `isGuiOpenedInClass(Class<?> clazz) {…}` and `isGuiOpenedInThisClass() {…}` which helps by filtering out calls from `ComponentClickEvents` which shouldn't be handled by the specific EventMethod. More on that in the chapter [Event-Logic](Event-Logic).
3. **Changes to Component-Placement**, making it possible to change components of a Gui while it is opened and overall better positioning of Components with and without defined `place`.

## How to update Code

This is such a new version of GuiAPI, that NO code from 1.x-Version has been used in v2.0 (already seen in the fact that it is now written in an entirely different programming-language). Therefore updating to v2.0 could seem impossible at first, needing completely new code. However this might not be the case as many variables and functions needed for final usage have been kept the same, though there are still mayor differences that everybody has to deal with BUT, even if you are not considering using any of the new features it is still adviced to use the new version since there are so many changes...