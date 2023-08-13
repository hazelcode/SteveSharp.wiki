# Create a Project

At your Program class, use the `using SteveSharp` to create a SteveSharp reference, then create a `Project` reference with a name, for example:
```csharp
using SteveSharp;

public class Program {
    public static void Main() {
        Project p = new Project();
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
```

Now you have your project ready for code!