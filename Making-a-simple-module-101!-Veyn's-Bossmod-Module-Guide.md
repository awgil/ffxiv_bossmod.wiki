# How do I go about starting to make a module? 

## Recording

You have 2 options that you can do now a days:

-> 1: You can set the replay's to automatically record while you're in a duty
![image](https://github.com/user-attachments/assets/4343c599-5d4a-47a2-921c-d55434de4bf1)

-> 2: You can manually start recording, and end the recording when you want to
![image](https://github.com/user-attachments/assets/63e01f69-714d-48dd-8c7e-5d5d7d4efda5)

Both are valid, personally I like to have it auto-record so I can go through after and view replays if I need to with existing modules, or even keep for protentional future projects.

Get to the boss in question, keep dps to a minimal, and you want to see *-every-* mechanic that the boss has. That way you don't have to go back in later because somehow you missed 1 mechanic and have to sit there for a round 2. (Most basic dungeons don't require sitting for a long time, but things like alliance raids can have multiple mechanics that are missed).

## Coding/Creating Initial Module
- If you weren't already, it helps having a coding software to do this (visual studio has a free version that everyone can use, if you like paid software I know some developers use FreeRider)

If you want an empty base to start off with, here's what you can paste into the new file:
```c#
namespace BossMod.Expansion.ContentType.ContentName.BossName;

public enum OID : uint
{

}

public enum AID : uint
{

}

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

  * `01BossNameHere` (In the case of eureka orthos for instance: DD60ServomechanicalMinotaur)  
  * Number at the front to indicate what boss this is, or even which group of ads your currently dealing with  
  * BossNameHere is the name of the boss, all one word.

```c#
public BossNameStates(BossModule module) : base(module)
```
* BossNameStates -- This is the name of the boss + states (example: DD60ServomechanicalMinotaurStates)

```c#
[ModuleInfo(BossModuleInfo.Maturity.Contributed, Contributors = "YourNameHere", GroupType = BossModuleInfo.GroupType.CFC, GroupID = x, NameID = y)]
```
* Maturity -- `Maturity.WIP` | `Maturity.Contributed` | `Maturity.Verified`
  * `Maturity.WIP` - Works, but not fully complete/there's still mechanics that either need to be added, tweaked, or just overall makes sure it works  
  * `Maturity.Contributed` - **SHOULD** be a fully complete module (all the mechanics are in there, AOE sizes are correct). Hasn't been checked over by the developer of the plugin, but should be 99% complete/should have majority of the kinks worked out  
  * `Maturity.Verified` - Veyn has either checked the module himself and seen that it works properly/as it should/the code is clean, or they created it themself (which at that point should also be at the level that is expected for the modules).   

Typically you want to start at WIP, and only put it as contributed once you know it all works as it should.


* Contributors = "" -- This is where you put whatever penname you would like here
* GroupID = x -- ***_In place of x, you want to put the zone location of where this boss takes place at._** To find this, either open up the massive spreadsheet through godbert (or if you have snd installed, you can use the built in spreadsheet browser there) and you'll find it under `contentfindercondition`

Example of it in snd. Godbert functions the same way.  
![image](https://github.com/user-attachments/assets/b1b032a4-6afe-4007-83b4-3199e65ca4b0)
![image](https://github.com/user-attachments/assets/cb773ba8-26f1-4bc4-920a-1c470cb7eca9)


* NameID = y -- ***_In place of y, you want to put the id of the boss that the module is for._** You can find this info under `bnpcname` in the spreadsheet.

And the last line: 
```c#
public class BossName(WorldState ws, Actor primary) : BossModule(ws, primary, new(x, z), new ArenaBoundsXXX(20));
```
* `BossName` is once again the name of the boss that you've used through this whole document  
* `new(x, z)` | x and z are the center/midpoint of your whole arena. Easy way to get this is if the boss recenters itself (if it does)    
* `new ArenaBoundsXXX(y)` is the shape of the arena. You have 3 pre-defined ones, and 1 custom one  
  * `new ArenaBoundsCircle(radius)` <-- Circle arena  
  * `new ArenaBoundsSquare(radius)` <-- Square arena  
  * `new ArenaBoundsRect(width, height)` <-- Rectangular arena, has more paramaters on top of what's here, but this is the basic  
  * `new ArenaBoundsCustom()` <-- this one I have thankfully not had to mess with, but this is used if you have some really odd shapes (like the 70 alliance raid with thunder god for instance). Will have to write up a guide with this in the future.

### How to create attack hints for the minimap
-- This is still a wip, I currently went to go get food, but want to get some feedback on the above so far to make sure it's clear and concise.