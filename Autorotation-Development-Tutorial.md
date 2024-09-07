For this small tutorial, we are going to be creating an autorotation for Machinist's 1-2-3 combo of Split Shot, Slug Shot, and Clean Shot. 

This guide will assume you have some basic knowledge of C# and programming, but _a lot_ of what makes an autorotation good is the logic behind why you cast certain abilities when. So if you can't contribute code directly, you might be able to help with improving the rotation from a logic level!

<!---
TODO: Expand on stateless rotations and how they differ from standard rotation plugins.
Rotations in VBM are completely stateless.
--->

# Creating an Autorotation File

In the `Autorotation` folder in the root of the `BossMod` project, navigate to the `Standard` folder and create a class called `StandardMCH.cs`. When you build the project later, the name of this file and details you add to it will show up in-game!

```csharp
namespace BossMod.Autorotation;

public class StandardMCH
{
    
}
```

Make sure the namespace is correctly set as `BossMod.Autorotation` and not `BossMod.Autorotation.Standard`.

Add the `RotationModuleManager manager` and `Actor player` parameters to the class. VBM uses these to run the autorotation. Also, set your class to inherit the `RotationModule` base class with the `manager` and `player` parameters. Lastly, seal the class by adding `sealed` after `public` where you define it. See the example below:

```csharp
public sealed class StandardMCH(RotationModuleManager manager, Actor player) : RotationModule(manager, player)
```

### Defining the Rotation Module

Inside of the class, create a `public static RotationModuleDefinition` function with the method `Definition()`, like so:

```csharp
public static RotationModuleDefinition Definition()
{
    
}
```

Inside this function, create and return a variable called `res` that contains a `new RotationModuleDefinition` with the following attributes:

1. Name - in this case, we're using *Standard MCH*
2. Description - make it whatever you want, I will use *Description*
3. Author - however you want to be identified, I am leaving it as *Author*
4. `RotationModuleQuality`, an enum for the status of the autorotation module - set this as `WIP`
5. Class - set this as `BitMask.Build((int)Class.MCH)` to set it as Machinist
6. Maximum level - set this to `100`

```csharp
var res = new RotationModuleDefinition(
    "Standard MCH",
    "Description",
    "Author",
    RotationModuleQuality.WIP,
    BitMask.Build((int)Class.MCH),
    100);

return res;
```

### Creating the Execute Function

Underneath the `RotationModuleDefinition`, create a `public override void Execute()` function. In the function parameters, provide the following:
1. `StrategyValues strategy` - strategies the rotation will implement, which we haven't covered yet
2. `Actor? primaryTarget` - the target of the player
3. `float estimatedAnimLockDelay` - self-explanatory
4. `float forceMovementIn` - how long until forced movement is coming, used during a boss module
5. `bool isMoving` - to know if you're moving, useful for casters

Lastly, add a `return` to your function.

```csharp
public override void Execute(
    StrategyValues strategy,
    Actor? primaryTarget,
    float estimatedAnimLockDelay,
    float forceMovementIn,
    bool isMoving)
{
    return;
}
```

### Initial Results

Your final file will look like this:

`StandardMCH.cs`
```csharp
namespace BossMod.Autorotation;

public sealed class StandardMCH(RotationModuleManager manager, Actor player) : RotationModule(manager, player)
{
    public static RotationModuleDefinition Definition()
    {
        var res = new RotationModuleDefinition(
            "Standard MCH",
            "Description",
            "Author",
            RotationModuleQuality.WIP,
            BitMask.Build((int)Class.MCH),
            100);

        return res;
    }

    public override void Execute(
        StrategyValues strategy,
        Actor? primaryTarget,
        float estimatedAnimLockDelay,
        float forceMovementIn,
        bool isMoving)
    {
        return;
    }
}
```

### Using Dev. Plugins

Build the project and load up the development plugin in-game by following these steps:

1. Open Dalamud's settings interface with `/xlsettings`
2. Navigate to the `Experimental` tab
3. Scroll down to `Dev Plugin Locations`
4. Enter the location of the built DLL from your IDE (in my case, `C:\Projects\CS\ffxiv_bossmod\BossMod\bin\x64\Debug\BossMod.dll`)
5. Click the `+` to add it as a dev. plugin location
6. Click the save icon on the bottom right
7. Navigate to Dalamud's plugin installer interface with `/xlplugins`
8. On the top of the sidebar, click `Dev Tools`
9. You should see `Boss Mod (dev plugin)` in the list
10. Disable your original Boss Mod plugin, then enable the developer version!

Once you navigate to the `Autorotation Presets` section of the plugin and add a module, you will see your new module!

![image](https://github.com/user-attachments/assets/ff12ad76-04c4-4e5c-be2c-cbe3dd7308e8)
