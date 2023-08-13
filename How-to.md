# Create a Project

```csharp
using SteveSharp;

public class Program {
    public static void Main(){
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