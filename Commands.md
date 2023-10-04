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

# /scoreboard

**Classes references:**  
[SteveSharp.Core.Score](https://github.com/hazelcode/SteveSharp/blob/main/Core/Score.cs)  

**Outside the function**, add this code to declare your scoreboard, this will initialize your scoreboard object in the code.
Please specify the `id` parameter at least. If is `dummy` type, skip the `type` parameter, else, specify that parameter, and if your scoreboard includes a name, also specify the `name` parameter
```csharp
Score MyScore = new Score("myScore");
```

## objectives
### add
**Outside the function**, to add the function, you will need to initialize your scoreboard object and **inside the function**, add the `AddObjective()` method of your scoreboard.
Example:
```csharp
Score MyScore = new Score("myScore");
MyFunction.WriteAllCommands(
    new string[]{
        MyScore.AddObjective()
    }
);
```
Result:
```mcfunction
scoreboard objectives add myScore dummy
```
You can add multiple objectives in a single instruction calling the `Score.AddObjectives()` method
```csharp
MyFunction.WriteAllCommands(
    new string[]{
        Score.AddObjectives(
            new Score[]{
                new Score("my"),
                new Score("three", "deathCount"),
                new Score("scoreboards", "used:warped_fungus_on_a_stick")
            }
        )
    }
);
```
Result:
```mcfunction
scoreboard objectives add my dummy
scoreboard objectives add three deathCount
scoreboard objectives add scoreboards used:warped_fungus_on_a_stick
```
but will be a trouble later when you will work using that scoreboards and will be illegible, I recommend declaring all the scoreboards before, and then execute the single instruction:
```csharp
Score My = new Score("my");
Score Three = new Score("three", "deathCount");
Score Scoreboards = new Score("scoreboards", "used:warped_fungus_on_a_stick");
MyFunction.WriteAllCommands(
    new string[]{
        Score.AddObjectives(
            new Score[]{
                My,
                Three,
                Scoreboards
            }
        )
    }
);
```
Result:
```mcfunction
scoreboard objectives add my dummy
scoreboard objectives add three deathCount
scoreboard objectives add scoreboards used:warped_fungus_on_a_stick
```