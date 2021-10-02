Now we start with the really big addition from version 2.0 of GuiAPI: **GUIs written in XML.** In this tutorial I will cover everything from some of the basics of XML over how to create your own .mgui-files with xml-code for a gui to the creating of a Gui-Instance based on this xml-code. So, lets start as there is a lot of ground to cover:

## XML-Basics

Generally, XML is build up out of two elements: Tags and Attributes. First let's start with Tags

### Tag

A Tag is the Element out of which all XML-Code is created. The Syntax for a Tag is: `<TagName></TagName>`. As you can see here already, there is always a Start-Tag and an End-Tag. You can distinguish between them because an End-Tag has a `/` before the TagName. Of course, the TagName of Start-Tag and End-Take must be the same. Between both Tags you have the Content of this Tag. Content could either be a String representing a value or more Tags _(although in Gui-XML it is only other Tags and never a value-string)_.

If you don't need a