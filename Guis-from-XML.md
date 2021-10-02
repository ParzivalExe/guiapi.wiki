Now we start with the really big addition from version 2.0 of GuiAPI: **GUIs written in XML.** In this tutorial I will cover everything from some of the basics of XML over how to create your own .mgui-files with xml-code for a gui to the creating of a Gui-Instance based on this xml-code. So, lets start as there is a lot of ground to cover:

## XML-Basics

Generally, XML is build up out of two elements: Elements and Attributes. First let's start with Elements

### Elements

All XML-Code is created out of Elements. The Syntax for an Element is: `<ElementName></ElementName>`. The `<...>` and `</...>` Part is called a Tag. As you can see here already, there is always a Start-Tag and an End-Tag. You can distinguish between them because an End-Tag has a `/` before the ElementName. Of course, the ElementNames of Start-Tag and End-Take must be the same. Between both Tags you have the Content of the Element. Content could either be a String representing a value or more Elements _(although in Gui-XML it is only other Elements and never a value-string)_.

If you don't need Content for an Element we could also write an Empty-Element with a self-closing Tag. A self-closing Tag can be written like this: `<ElementName/>`.

### Attributes

Attributes can further define an Element and therefore give it additional values to work with. The syntax of an Attribute looks like this: `attrName="attrValue"`. As you can see, here too the value can only be given as Text/String. You can add an Attribute to an Element by writing it into the Start-Tag like this:

```
<ElementName attr0="attr0Value" attr1="attr1Value"...></ElementName
```

or of course

```
<ElementName attr0="attr0Value" attr1="attr1Value"/>
```

## Prolog

Every XML-Document must start with the Prolog which holds important information like the version and character-encoding the program using this XML-Document must know about. This sounds rather complicated but in general, it is actually pretty easy as most of the time (like with GuiAPI) you will simply use the following Prolog as most programs can understand this type of XML-Document:

```
<?xml version="1.0" encoding="UTF-8"?>
```

...