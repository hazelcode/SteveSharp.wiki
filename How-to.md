# Create a Project

**Classes references:**  
[SteveSharp.Project](https://github.com/hazelcode/SteveSharp/blob/main/Project.cs)

At your Program class, use the `using SteveSharp` to create a SteveSharp reference, then create a `Project` reference with a name, for example:
```csharp
using SteveSharp;

namespace Example {
    public class Program {
        public static void Main() {
            Project p = new Project();
        }
    }
}
```
Then, provide this arguments:

`name`: The output folder name for the project, this can be used as a relative directory.

`description`: This description is the pack description for the `pack.mcmeta` metadata file.

`id`: This is the namespace that will be created for the datapack.

`pack_format`: The pack format for the `pack.mcmeta` metadata file.

`load`: The function name for the Minecraft's `load.json` tag file

`main`: The function name for the Minecraft's `tick.json` tag file

```csharp
using SteveSharp;

namespace Example {
    public class Program {
        public static void Main() {
            Project p = new Project(
                name: "SteveSharp Project",
                description: "This is a SteveSharp Project",
                id: "stevesharp",
                pack_format: 15,
                load: "load",
                main: "main"
            );
        }
    }
}
```

Now you have your project ready for code!

# Create a Function

**Classes references:**  
[SteveSharp.Function](https://github.com/hazelcode/SteveSharp/blob/main/Function.cs)  
[SteveSharp.FileOrganizer](https://github.com/hazelcode/SteveSharp/blob/main/FileOrganizer.cs)  

Now that you have your project code ready, let's create a function.
To create a new function, you need to create a `Function` reference with a name, for example, the function name
```csharp
Function Load = new Function();
```
And then, provide the path of the function
```csharp
Function Load = new Function("data/stevesharp/functions/load.mcfunction");
```
**Pro Tip**: You can reference a namespaced function with the `FileOrganizer.GetFunctionPath()` method
```csharp
Function Load = new Function(FileOrganizer.GetFunctionPath("stevesharp:load"));
```
**Pro Tip**: You can optionally add an initial command
```csharp
FileOrganizer FO = new FileOrganizer();
Function Load = new Function(FO.GetFunctionPath("stevesharp:load"), "say Hello!");
```

## Write a Function

**Classes references:**  
[SteveSharp.Function](https://github.com/hazelcode/SteveSharp/blob/main/Function.cs)  
[SteveSharp.FileOrganizer](https://github.com/hazelcode/SteveSharp/blob/main/FileOrganizer.cs)  
[SteveSharp.Core.Execute](https://github.com/hazelcode/SteveSharp/blob/main/Core/Execute.cs)  
[SteveSharp.Core.Entity](https://github.com/hazelcode/SteveSharp/blob/main/Core/Entity.cs)  
[SteveSharp.Core.Chat](https://github.com/hazelcode/SteveSharp/blob/main/Core/Chat.cs)  

You have created a function, now you will write your commands in a function.

How can you write a function? with the `WriteAllCommands` method of your function, and then, write multiple commands in a string array:

```csharp
Load.WriteAllCommands(
    new string[] {
        "say Hello World!"
    }
);
```
There are so much methods to write your commands, but you will need to import the `SteveSharp.Core` using
For example:
```mcfunction
execute as @a at @s run say Hello World!
execute as @a at @s run kill @s
```
You will write something like this:
```csharp
Function Load = new Function(FileOrganizer.GetFunctionPath("stevesharp:load"));
Load.WriteAllCommands(
    new string[] {
        Execute.Write(
            Execute.Asat(Entity.Everyone),
            new string[] {
                Chat.Say("Hello World!"),
                Entity.Kill(Entity.Self)
            }
        )
    }
);
```

Finally, the entire code will look something like this:

```csharp
using SteveSharp;
using SteveSharp.Core;

namespace Example {
    public class Program {
        public static void Main() {
            Project p = new Project(
                name: "SteveSharp Project",
                description: "This is a SteveSharp Project",
                id: "stevesharp",
                pack_format: 15,
                load: "load",
                main: "main"
            );
            Function Load = new Function(FileOrganizer.GetFunctionPath("stevesharp:load"));
            Load.WriteAllCommands(
                new string[] {
                    Execute.Write(
                        Execute.Asat(Entity.Everyone),
                        new string[] {
                            Chat.Say("Hello World!"),
                            Entity.Kill(Entity.Self)
                        }
                    )
                }
            );
        }
    }
}
```

Now you have created and written a function with SteveSharp!