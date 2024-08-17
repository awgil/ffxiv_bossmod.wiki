# How do I go about starting to make a module? 

## Recording

You have 2 options that you can do now a days:

-> 1: You can set the replay's to automatically record while you're in a duty
![image](https://github.com/user-attachments/assets/4343c599-5d4a-47a2-921c-d55434de4bf1)

-> 2: You can manually start recording, and end the recording when you want to
![image](https://github.com/user-attachments/assets/63e01f69-714d-48dd-8c7e-5d5d7d4efda5)

Both are valid, personally I like to have it auto-record so I can go through after and view replays if I need to with existing modules, or even keep for protentional future projects.

Get to the boss in question, keep dps to a minimal, and you want to see *-every-* mechanic that the boss has. That way you don't have to go back in later because somehow you missed 1 mechanic and have to sit there for a round 2. (Most basic dungeons don't require sitting for a long time, but things like alliance raids can have multiple mechanics that are missed).

## How to view a replay

![image](https://github.com/user-attachments/assets/599f1f54-16de-4605-a204-9bb9b3fa471c)

When you open up the replay manager, you can use the button at `1` to open a file browser and locate where you keep your replays. By default they get stored in `%appdata% -> XIVLauncher/pluginConfigs/BossMod/replays`. This is what you're going to initially see  

![image](https://github.com/user-attachments/assets/b496808f-2f2a-4ad8-aa58-bd626bbe5532)

1. Is your timeline, this will let you scrub through your whole recording and pause/play for parts of the fight
2. Shows all your active party members and the information about them (targeting, hp, status's they have)
---> The target is important for later, because that will contain the bossID needed for a part in the module to pull specific encounter information
3. Will show you all of the actors in the fight (including ones that square hides behind the scenes/untargetable mobs that you do see)
4. is where we'll be grabbing a lot of our module info for later. We won't need this IMMEDIATELY starting this out, but it's nice to know where it is. 

## Coding/Creating Initial Module
- If you weren't already, it helps having a coding software to do this (visual studio has a free version that everyone can use, if you like paid software I know some developers use FreeRider)

If you want an empty base to start off with, here's what you can paste into the new file:
```c#
namespace BossMod.Expansion.ContentType.ContentName.BossName;

public enum OID : uint
{
    Boss = 0x0,
}



public enum AID : uint
{

}

class BossNameStates : StateMachineBuilder
{
    public BossNameStates(BossModule module) : base(module)
    {
        TrivialPhase()
            ;
    }
}

[ModuleInfo(BossModuleInfo.Maturity.WIP, Contributors = "YourNameHere", GroupType = BossModuleInfo.GroupType.CFC, GroupID = x, NameID = y)]
public class BossName(WorldState ws, Actor primary) : BossModule(ws, primary, new(x, z), new ArenaBoundsXXX(20));
```

There's a lot to break down here, so let's start from the top here:
```c#
namespace BossMod.Expansion.ContentType.ContentName.BossName;
```
The things that you need to edit:  
* `Expansion` -- What expansion is this in?   
  * `RealmReborn` | `Heavensward` | `Stormblood` | `Shadowbringers` | `Endwalker` | `Dawntrail`  
* `ContentType` -- What content is it? Dungeon? Trial? Extreme? Deep Dungeon?   
* `ContentName` -- What is this from? Castrum3ElectricBoogalo? EurekaOrthos | -- Usually put the name of the dungeon/content here  
* `BossName` -- Good formatting for this is usually the following (especially in dungeons).   

**_Do note: this is used in the rest of the script as well, so remember to reference it a lot_**  

  * `xxBossName` (In the case of eureka orthos for instance: DD10GancanaghStates)  
  * `xx` Number at the front to indicate what boss this is, or even which group of ads your currently dealing with  
  * `BossName` is the name of the boss, all one word.

```c#
public enum OID : uint
{
    Boss = 0x0,
}
```

**This is just as important to have, don't be me and leave this empty initially**  
* `Boss = 0x0` is in reference to what the boss's ID is. When you are viewing a replay, you'll notice in the party tab/All actor's tab the section that say's `target`. This contains the bossID that needs to go in front of `Boss = 0x`. In this case, it would be: `Boss = 0x3D54,`  

example of the party tab  
![image](https://github.com/user-attachments/assets/dae628e2-123b-454c-afcc-cd7612e2ed6a)

example of the all actors tab (typically the one with the lowest health is the safest one to assume this is the boss)
![image](https://github.com/user-attachments/assets/21cb73d0-9d4e-41bd-8662-5dd6b1bff6f5)




```c#
class BossNameStates : StateMachineBuilder
{
    public BossNameStates(BossModule module) : base(module)
    {
        TrivialPhase()
            ;
    }
}
```
* `BossNameStates` -- This is the name of the boss + states (example: DD10GancanaghStates)

```c#
[ModuleInfo(BossModuleInfo.Maturity.Contributed, Contributors = "YourNameHere", GroupType = BossModuleInfo.GroupType.CFC, GroupID = x, NameID = y)]
```
* Maturity -- `Maturity.WIP` | `Maturity.Contributed` | `Maturity.Verified`
  * `Maturity.WIP` - Works, but not fully complete/there's still mechanics that either need to be added, tweaked, or just overall makes sure it works  
  * `Maturity.Contributed` - **SHOULD** be a fully complete module (all the mechanics are in there, AOE sizes are correct). Hasn't been checked over by the developer of the plugin, but should be 99% complete/should have majority of the kinks worked out  
  * `Maturity.Verified` - Veyn has either checked the module himself and seen that it works properly/as it should/the code is clean, or they created it themself (which at that point should also be at the level that is expected for the modules).   

Typically you want to start at WIP, and only put it as contributed once you know it all works as it should.


* `Contributors = "YourNameHere"` -- This is where you put whatever penname you would like here
* `GroupID = x` -- ***_In place of x, you want to put the zone location of where this boss takes place at._** To find this, either open up the massive spreadsheet through godbert (or if you have snd installed, you can use the built in spreadsheet browser there) and you'll find it under `contentfindercondition`

Example of it in snd. Godbert functions the same way.  
![image](https://github.com/user-attachments/assets/b1b032a4-6afe-4007-83b4-3199e65ca4b0)
![image](https://github.com/user-attachments/assets/cb773ba8-26f1-4bc4-920a-1c470cb7eca9)


* `NameID = y` -- ***_In place of y, you want to put the id of the boss that the module is for._** You can find this info under `bnpcname` in the spreadsheet.

And the last line: 
```c#
public class BossName(WorldState ws, Actor primary) : BossModule(ws, primary, new(x, z), new ArenaBoundsXXX(20));
```
* `BossName` is once again the name of the boss that you've used through this whole document  
* `new(x, z)` | x and z are the center/midpoint of your whole arena. Easy way to get this is if the boss recenters itself (if it does). Another way to check it out if with the plugin `Hyperborea`. Not only is it great for screenshots, but also great for just be able to walk in area's that the game normally wouldn't let you re-visit.      
* `new ArenaBoundsXXX(y)` is the shape of the arena. You have 3 pre-defined ones, and 1 custom one  
  * `new ArenaBoundsCircle(radius)` <-- Circle arena  
  * `new ArenaBoundsSquare(radius)` <-- Square arena  
  * `new ArenaBoundsRect(width, height)` <-- Rectangular arena, has more paramaters on top of what's here, but this is the basic  
  * `new ArenaBoundsCustom()` <-- this one I have thankfully not had to mess with, but this is used if you have some really odd shapes (like the 70 alliance raid with thunder god for instance). Will have to write up a guide with this in the future.

Here's what the full start of what one would look like as an example: 
```c#
namespace BossMod.Endwalker.DeepDungeon.EurekaOrthos.DD10Gancanagh;

public enum OID : uint
{

}

public enum AID : uint
{

}

class DD10GancanaghStates : StateMachineBuilder
{
    public DD10GancanaghStates(BossModule module) : base(module)
    {
        TrivialPhase()
            ;
    }
}

[ModuleInfo(BossModuleInfo.Maturity.WIP, Contributors = "YourNameHere", GroupType = BossModuleInfo.GroupType.CFC, GroupID = 897, NameID = 1224)]
public class DD10Gancanagh(WorldState ws, Actor primary) : BossModule(ws, primary, new(-300, -300), new ArenaBoundsSquare(20));
```

Once this is all created and done right, you just have to build the plugin yourself, and either load it up in game or through UIDev. 

### How to create attack hints for the minimap. 

Now that the above is done and you've build the plugin, you should be able to start grabbing the important information from the replay's. Re-open the replay management ui, and find the replay that you have saved on your pc:  
![image](https://github.com/user-attachments/assets/599f1f54-16de-4605-a204-9bb9b3fa471c)



-- This is still a wip, I currently went to go get food, but want to get some feedback on the above so far to make sure it's clear and concise.