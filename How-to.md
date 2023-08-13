# Create a Project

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

Now that you have your project code ready, let's create a function.
To create a new function, you need to create a `Function` reference with a name, for example, the function name
```csharp
Function Load = new Function();
```
And then, provide the path of the function
```csharp
Function Load = new Function("data/stevesharp/functions/load.mcfunction");
```
**Pro Tip**: You can reference a namespaced function with the `GetFunctionPath()` method of a `FileOrganizer` reference
```csharp
FileOrganizer FO = new FileOrganizer();
Function Load = new Function(FO.GetFunctionPath("stevesharp:load"));
```
**Pro Tip**: You can optionally add an initial command
```csharp
FileOrganizer FO = new FileOrganizer();
Function Load = new Function(FO.GetFunctionPath("stevesharp:load"), "say Hello!");
```

Now you have created a function with SteveSharp!