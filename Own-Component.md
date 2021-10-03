You have finally come to the end-boss, creating your own Components. In this Chapter I will first tell you how you can create your own component and give them a specific logic, then how to update this component so that it also supports XML.

## Creating Component

Every Component you create must in some way inherit from `Component`, so your first step is to create a new Class and extend it from Component

```plaintext
public class ExecuteCommandComponent extends Component {

}
```

As you might already guess from the Class-Name, we want to create a Component, that will perform a specific Command for a Player when he clicks the Component. 

Next we must create the Constructor for your new Component and also implement the parent constructor with a super-call.

```
public ExecuteCommandComponent(ComponentMeta meta) {
    super(meta);
}
```

Now, we must implement the one abstract function given in Component: `componentClicked(...)`

```
@Override
public void componentClicked(HumanEntity whoClicked, Gui gui, InventoryAction action, int slot, ClickType clickType) {
    //Content
}
```

As you might have already guessed, this function is always called, when the Component is clicked, so this is the function where most of the logic must be implemented. So let's start with exactly that.

```
if(whoClicked instanceof Player) {

    if(command != null) {
        ((Player) whoClicked).performCommand(command);
    }else{
        whoClicked.sendMessage("This component has no Command implemented right now");
    }

}else{
    whoClicked.sendMessage("Normally, only players can click Components");
} 
```

Now, as you might already have noticed, command is not yet implemented. Therefore we also have to create a new field `command`

```
private String command;
```

and add the getter and setter for this field

```
public void setCommand(String command) {
    this.command = command;
}

public String getCommand() {
    return command;
}
```

It might also be a good idea to overhaul your constructor and create a completely new one so that we can create this component and give the command for it directly when we create it

```
public ExecuteCommandComponent(ComponentMeta meta, String command) {
    super(meta);
    this.command = command;
}

public ExecuteCommandComponent(ComponentMeta meta) {
    this(meta, null);
}
```

Great, we have now finished creating a component. You can test this component by adding it to the Gui like any other Component that comes default with GuiAPI. The whole class should now look like this:

```
public class ExecuteCommandComponent extends Component{
    
    private String command;
    
    public ExecuteCommandComponent(ComponentMeta meta, String command) {
        super(meta);
        this.command = command;
    }

    public ExecuteCommandComponent(ComponentMeta meta) {
        this(meta, null);
    }
    
    @Override
    public void componentClicked(HumanEntity whoClicked, Gui gui, InventoryAction action, int slot, ClickType clickType) {
        if(whoClicked instanceof Player) {
            
            if(command != null) {
                ((Player) whoClicked).performCommand(command);
            }else{
                whoClicked.sendMessage("This component has no Command implemented right now");
            }
            
        }else{
            whoClicked.sendMessage("Normally, only players can click Components");
        }
    }

    public void setCommand(String command) {
        this.command = command;
    }

    public String getCommand() {
        return command;
    }
}
```