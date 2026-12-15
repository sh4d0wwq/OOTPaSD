# Shape Studio · WPF drawing editor

**C# · WPF · Plugins**

Draw lines, ellipses and polygons, then explore how the editor loads additional shapes from plugins.

## Getting started

Open [WpfApp1.sln](WpfApp1.sln) in Visual Studio on Windows with the .NET desktop workload. Build the solution and launch `WpfApp1`.

## Code guide

[Editor](WpfApp1) · [Star plugin](Plugin) · [Trapezoid plugin](TrapezyPlugin)

Compare the two implementations of `IShapePlugin`, then follow `PluginLoader` and `ShapeRegistry` to see how a new shape reaches the editor.

---

Laboratory project for discipline "Object Oriented Technologies of Programming and System Design" · Yahor Lashchenka
