# Note
We will include the `SteveSharp.Core` using for all the commands.

You might have a [Project](https://github.com/hazelcode/SteveSharp/wiki/How-to#create-a-project) created.

The commands will be written inside of [functions](https://github.com/hazelcode/SteveSharp/wiki/How-to#write-a-function).

# /say

**Classes references:**  
[SteveSharp.Core.Chat](https://github.com/hazelcode/SteveSharp/blob/main/Core/Chat.cs)  

You can execute `/say` by calling the `Chat.Say()` method

For example:
```csharp
Chat.Say("Hello World!")
```
Result:
```mcfunction
say Hello World!
```

# /tellraw

**Classes references:**  
[SteveSharp.Core.Chat](https://github.com/hazelcode/SteveSharp/blob/main/Core/Chat.cs)  
[SteveSharp.JsonShapes.TextComponent](https://github.com/hazelcode/SteveSharp/blob/main/JsonShapes/TextComponent.cs)  

This is a more complicated instruction, you can check the [TextComponent](https://github.com/hazelcode/SteveSharp/blob/main/JsonShapes/TextComponent.cs) class to write the message structure.

You need to call the `Chat.Out()` method, giving a **specific argument**: You need to initialize an array of [TextComponent](https://github.com/hazelcode/SteveSharp/blob/main/JsonShapes/TextComponent.cs)s

```csharp
Chat.Out(
    new TextComponent[] {
        
    }
)
```
And then, add a [TextComponent](https://github.com/hazelcode/SteveSharp/blob/main/JsonShapes/TextComponent.cs) inside of the array, to create a TextComponent:
```csharp
Chat.Out(
    new TextComponent[] {
        new TextComponent {
            
        }
    }
)
```
And then, specify the `text`, and another property if you want (the code is yours)
```csharp
Chat.Out(
    new TextComponent[] {
        new TextComponent {
            text = "This is my /tellraw",
            color = "green",
            italic = true,
            underlined = true
        }
    }
)
```
Another benefit: Because the method uses an array of TextComponents, you can write multiple texts like in the commands!
```csharp
Chat.Out(
    new TextComponent[] {
        new TextComponent {
            text = "This is my",
            color = "aqua",
            italic = true
        },
        new TextComponent {
            text = "/tellraw",
            color = "green",
            italic = true,
            underlined = true
        }
    }
)
```