I'll qualify everything I'm about to type with this:
I don't actually know what I'm doing yet. Cool, let's jump right in!
Props to Zeal, Dave_pilot, Naizarak, Cunnah and Ex0 for their help, and Damodredd for their support!

This guide is making missions from scratch - not copying existing missions (which is probably easier to start with). This guide will be continuously updated as I learn to do more things.

# Where to Make Missions
There is no in-game mission editor for ArmA Reforger like there is for ArmA 3. There's the Game Master mode, which is similar to Zeus game play, but the actual scenario editing software is in the ArmA Reforger Tools. Whilst this will be much harder to learn, it also removes all of the barriers that the mission editor had in ArmA 3, so the possibilities are genuinely endless, even if the way to get there is much harder.

To download the ArmA Reforger tools go to your Steam library and select the tick box "Tools" in the top left drop down menu:
![image](https://user-images.githubusercontent.com/12444116/169336203-9b907a6c-46c8-4f1f-af76-f2b27d0eeae4.png)

Once its downloaded and you open it up, you have to create a new project - this is essentially creating the mission folder that the ArmA Reforger Tools will save everything. For this tutorial I've called this "My First Mission" and put it in a folder linked to this GitHub (the default should be fine). If, going forward, you have Mod Dependencies, you can add them here:

![image](https://user-images.githubusercontent.com/12444116/169336723-557b2f7a-a180-4def-853c-6ee11db71d78.png)

Once you've opened your project, click on the "World Editor" under quick launch:
![image](https://user-images.githubusercontent.com/12444116/169337004-c0ad2138-0b5d-4806-bad5-80159000ee88.png)

So at this point, your screen should look like this:
![image](https://user-images.githubusercontent.com/12444116/169337331-8921587c-f8ee-4663-8d90-236c1d6b6313.png)

# Creating the World
Islands and missions are both now called "Worlds." Missions are what are called "SubScenes" of existing worlds, such as the Everon map (called Eden in the filepaths).

So firstly we need to open Eden, by clicking on the open symbol, the opening ArmAReforger>Worlds>Eden>Eden.ent:
![image](https://user-images.githubusercontent.com/12444116/169338010-54e2bfd4-a02e-46a8-871a-faba6df12998.png)

Once you click OK and have waited for it to load, you'll be plopped in the ocean. Do not despair! You have not done anything wrong! But because Everon is an island, the square world map has ocean around all of the edges, and the camera defaults to the bottom left hand corner of the world. Either navigate to the island using WASB (scroll wheel changes the Camera speed, or you can click "Camera" at the top to set a speed) or open the "default" layer, select and object and press F to zoom to it:
![image](https://user-images.githubusercontent.com/12444116/169338505-3f821665-d7c8-4709-9b8d-77f2433b2467.png)

## Creating a SubScene
At the moment we have the Everon map open in the editor - so you are editting the game itself. So don't touch anything. To create a mission, we want to create a 'SubScene'. Do this by clicking on the "Create New World" icon and ticking the Sub-scene box:
![image](https://user-images.githubusercontent.com/12444116/169339076-48d5f8e2-f125-4542-b38f-5a8d938d45fd.png)


Now it'll probably drop you back in the ocean at the bottom left hand corner, but don't worry, you can navigate back to the island in the same way!

Now one of the things we don't want to do is to accidentally move buildings around when we're trying to place things. SO right click ont he default layer under Eden and click on "Lock." You'll still be able to select objects on the Eden default layer, however you won't be able to delete or edits things.

![image](https://user-images.githubusercontent.com/12444116/169341248-f448d2a2-a6a0-44a4-a000-23a46f05445c.png)

When it's locked the layer should look like this:

![image](https://user-images.githubusercontent.com/12444116/169341460-30d55dd4-072e-47d6-85ca-c87530d7ff2b.png)

Now we need to save our Sub Scene. First, we need to create a new folder in the project folder called "Worlds." (**N.B. When writing this tutorial the first time around I did not do this bit so some of the screenshots may not match**). Go back to the Resource Browser, it should still be open as a different window to the World Editor.

When in the Resource Browser click on "create" (**ignore the files in my project folder, this is a mistake**):

![image](https://user-images.githubusercontent.com/12444116/169386821-9f20e106-d747-49f1-9d60-3cdfb3a4737b.png)

Select "New Folder" and call it "Worlds":

![image](https://user-images.githubusercontent.com/12444116/169386908-f293f1ec-8dcc-440e-b99c-985c3ff74925.png)


Save it by going onto "File" and clicking "Save World As":

![image](https://user-images.githubusercontent.com/12444116/169341799-0b558908-2038-49a3-baf9-f0c8ecca1bf7.png)

I'm just going to call mine "MyFirstMissionWorld", and select the worlds folder within your project folder.

![image](https://user-images.githubusercontent.com/12444116/169387281-c6fb467a-44df-4785-b9a2-af2fc4c4902f.png)


## Creating Layers
Now in order to keep things neat and tidy, we're going to need to create layers. I suggest three at the moment for a basic mission - System, BluFor and OpFor - but really it's entirely up to you. I don't think layers have a function other than neatness. To create a layer, right click on your world (mine's name isn't showing for some reason) and "Create Layer." You can also rename the default layer:

![image](https://user-images.githubusercontent.com/12444116/169342733-e3255db4-4ed9-45e5-8f8e-11178d7fb2e3.png)

![image](https://user-images.githubusercontent.com/12444116/169342771-e5d505a3-5b51-4686-9a69-f53b81c3f7fa.png)

# Mission Set Up
So far we haven't actually told the tools that we're making a new scenario. The first thing we need to do is to tell the game which GameMod we're using. By being able to make prefab game modes, we could see communities making a mod with their preset mission templates that can just be dropped in and are exactly how the community wants it.

For now, we'll use the Plain game mode PreFab already provided. Everything we add to the mission will be added via the Resource Browser, whether that's system managers, AI groups or even waypoints:
![image](https://user-images.githubusercontent.com/12444116/169344267-ed509af3-88e4-4c24-93a4-dbf790b75749.png)

## Game Mode
The first thing we're going to add is the GameMode. You can either use the search tool for this, or navigate to it by going on ArmAReforger>Prefabs>MP>Modes>Plain, then add it by clicking and dragging the .ent file onto the map (make sure your system layer is active):
![image](https://user-images.githubusercontent.com/12444116/169344787-eb2bfde7-4c94-470a-b3db-2d241c10d0e0.png)

On the right you can see the "Object Properties." This menu is very important, and we'll be coming onto it later:

![image](https://user-images.githubusercontent.com/12444116/169345620-6144dc9f-6b53-430b-aa6f-bfc3af3101b7.png)

At the moment, don't change anything on here. One thing to note is that this gives unlimited player respawns!

## Factions
Unlike ArmA 3, factions are not preset in the game. Each mission can prescribe its own factions, with their own flags. These are managed through Faction Manager modules. Again to keep things simple we'll use a PreFab Faction Module that adds factions for the US and USSR. This can be found in the Resource Browser under ArmAReforger>Prefabs>MP>Managers>Factions. The one we're going to use is "FactionManager_USxUSSR.et". Click and drag it onto the map as before:
![image](https://user-images.githubusercontent.com/12444116/169346518-09be2090-6111-4524-9d94-966e628878c3.png)

If you check the Object Properties you can see that it adds two Playable Factions - the US and USSR, with callsign and arsenal configs already defined:
![image](https://user-images.githubusercontent.com/12444116/169346739-05b23892-2f8e-4eb6-be2b-5d05fbc79941.png)

## Loadouts
Loadouts are again managed by a Loadout Manager, and again we'll be using the prefab that adds loadouts for the US and USSR factions. This can be found under ArmAReforger>Prefabs>MP>Managers>Loadouts, and is called "LoadoutManager_USxUSSR.et":
![image](https://user-images.githubusercontent.com/12444116/169347716-53de6005-c6fa-44a2-a8bf-af5d8b241458.png)

Once you've added it, if you check the Object Properties you'll see 10 Player Loadouts, 5 for the US and 5 for the USSR:

![image](https://user-images.githubusercontent.com/12444116/169347989-fd6437e3-d452-4198-974c-88b1bd964021.png)

## Perception and HitReg Managers
Now in order for the game to work properly, you need to drop in prefab Perception and HitReg managers. Honestly right now I'm not 100% sure what they do, except that perception is to do with seeing things and hitreg is presumable to do with hit registration.

The prefab perception manager can be found under ArmAReforger>Prefabs>World>Game and the HitReg manager under ArmA Reforger>Prefabs>MP:

![image](https://user-images.githubusercontent.com/12444116/169348404-9ee347a3-045a-4697-b2f6-6ab326cd1612.png)

![image](https://user-images.githubusercontent.com/12444116/169348510-572999eb-5eb9-48f5-9acb-c92a893bcc6d.png)

OK, we're now ready to start adding some soldiers! Your hierarchy should look something like this:
![image](https://user-images.githubusercontent.com/12444116/169348750-8b911d9e-2468-4ab7-9529-857eea39996c.png)

# Adding Players
So you can make groups Playable, similar to how ArmA 3 works, but I'm not that far into this yet so for now we'll add a Spawn point for us to start at! For a PvE mission you'll obviously do one spawn points for one faction, for PvP you'll need 2. For this though, I'm just going to add a US spawn point.

## Change Active Layer
Firstly, for neatness, we need to change the active layer from System to BluFor. Do this by right clicking the BluFor Layer and clicking "Set as active":

![image](https://user-images.githubusercontent.com/12444116/169349996-001dbce6-b67d-419f-ac51-f44f833351e2.png)

## Adding Spawn point
In the Resource Browser navigate to ArmAReforger>Prefabs>MP>Spawning and drag "SpawnPoint_US.et" onto the map:
![image](https://user-images.githubusercontent.com/12444116/169350230-9caa7140-10f4-41eb-897b-7380039c350d.png)


Now the location of this one actually does matter, as it is where you will spawn! I'm doing a mission to defend the town of Laruns, so I'm going to drag the spawn point into the centre of town. It's best to move things that need to stick on the ground in the "Ground Manipulation" mode:

![image](https://user-images.githubusercontent.com/12444116/169350865-a32e98d0-8f84-4aba-bae1-ddb7d8608b16.png)

If your object does go into the sky or fall through the floor, don't panic, you can right click on it and select "Snap to ground" to put it at ground level:
![image](https://user-images.githubusercontent.com/12444116/169351066-11378088-da5b-456a-ab27-9ee645a87c2d.png)

We'll have to force a faction, otherwise if we try to preview it won't know what to spawn us as and will stick us in the ocean. Navigate back to the Sysem layer and click on the GameMode_Plain1:

![image](https://user-images.githubusercontent.com/12444116/169351985-7bddf951-88b7-4be6-b675-d53bb7fc9fb6.png)

On Object Properties at the right, click on the component "SCR_AutomaticRespawnHandlerComponent":

![image](https://user-images.githubusercontent.com/12444116/169352156-c7a819c8-7303-4d6f-9cc5-b8c95116c228.png)

Then select Forced Faction as the US (you can also force a loadout, otherwise you'll be randomly assigned one of the US loadouts):
![image](https://user-images.githubusercontent.com/12444116/169352284-adfe5afd-0bbc-477a-80d2-d0f0a2be1316.png)

**If you get a -1, try saving the world and reopening it, or even just clicking on a different object then clicking back on.**


Exciting times - at this point you can actually join the game! Click on the green "Play" icon to spawn in!
![image](https://user-images.githubusercontent.com/12444116/169351499-04f09e09-93ed-4c44-b8da-d7807a071c96.png)


![image](https://user-images.githubusercontent.com/12444116/169352393-0562edb3-8b36-4656-aee2-a5beeeb99660.png)

Press "Escape" on your keyboard to return to the editor (Control + Escape will bring up the ingame menu).

# Adding AI
Now we need some people to shoot...

## Adding AI World
Before we add any AI groups, however, we need to add what's called an "AI World." This is basically activating the AI - I suspect there's some clever functionality to this to allow modding of AI behaviour, but for now we'll go with the default prefab.

Firstly, change your active layer back to system. Then navigate in the Resource Browser to ArmAReforger>Prefabs>AI and drag "SCR_AirWorld.et" into the map:
![image](https://user-images.githubusercontent.com/12444116/169353163-b197b471-6d68-465f-ad2a-bc49b933db5e.png)

Now we've done this, we need to add a Navmesh. This tells the AI where it can move. Click on the SCR_AIWorld_1 and select "NavmeshWorldComponent" from the Object Properties:

![image](https://user-images.githubusercontent.com/12444116/169353529-4e5c3a93-ae19-4c2f-8acd-2a3eb474b2a1.png)

Then click the ... next to Navmesh file:

![image](https://user-images.githubusercontent.com/12444116/169353679-7763e96c-77ba-4669-a6e3-35f8fa8721b2.png)

The one I've been using has been ArmAReforger>Worlds>MP>CTI_Campaign_Eden.nmn:

![image](https://user-images.githubusercontent.com/12444116/169353834-da2b7bf6-4e99-49b0-9d73-70d353342b1f.png)

And click OK. Now your AI will know where they can walk! If you want vehicles, I think you can Enable the second NavmeshWorldComponent and add the vehicle NavMesh file.

## Adding an AI Group
Once again we'll be using one of the prefab groups, but I will be showing you how to add new soldiers. Adding a base group just means you'll have to add all of the soldiers manually!

Firstly, set OPFOR as your active layer. Then, in the Resource Browser, navigate to ArmAReforger>Prefabs>Groups>OPFOR, and select which group you want to spawn - I'll be going with "Group_USSR_MachineGunTeam.et":
![image](https://user-images.githubusercontent.com/12444116/169354357-04071a47-27c2-4e55-ac66-f2021d92fa84.png)

Whereever you drag this object, the group will spawn (so long as you have ticked the "Spawn Immediately" box, which is on be default). However, my group is a little small, so I want to add a couple of soldiers!

This is done by going on the Object Properties and clicking the + symbol next to Unit Prefab Slots:

![image](https://user-images.githubusercontent.com/12444116/169354607-132624ea-eca2-4342-83fa-1052f7df073a.png)

Once you've clicked the +, it'll add an empty slot. You need to tell the tool which character ou want to use, so click the .. symbol on the 2 row:

![image](https://user-images.githubusercontent.com/12444116/169354765-2d4da755-a690-40e3-84c9-88c2547d084d.png)

Then navigate to ArmAReforger>Prefabs>Characters>Factions>OPFOR>USSR_Army and select the character you want, I've gone for a Rifleman:

![image](https://user-images.githubusercontent.com/12444116/169355559-3f22cb35-36e8-4971-ba4b-eab83066981d.png)

I've added an RTO too for good measure. Your AI group will be stood whereever you put it and will react to incoming fire or seeing and enemy etc. Click the green play button and go fight them if you like!

## Adding waypoints
Let's get these guys moving. ArmA Reforger adds quite a few waypoints, some that seem to act (to some extent) like the BIS_fnc_taskDefend and BIS_fnc_taskattack functions of ArmA 3.

Waypoints can be added (there may be other ways) by adding one from the Resource Browser. You can find the prefab waypoints under ArmaReforger>Prefabs>AI>Waypoints. I'm adding an Attack waypoint:
![image](https://user-images.githubusercontent.com/12444116/169358580-c086717a-05ae-44a1-b7e9-4f4b6fdc34f3.png)

Under Object Properties give the Waypoint a Name, I'm calling mine "Attack1":

![image](https://user-images.githubusercontent.com/12444116/169358676-2bb1582e-0665-4685-8d41-4b09c0709d65.png)

Go back to your AI squad, go to the Object Properties and scroll down to Group Waypoints. Click on the + next to "Static Waypoints" (not Scripted):

![image](https://user-images.githubusercontent.com/12444116/169357901-b620b158-75f1-4df3-abd0-4471d5d4572c.png)

Type in the name of your waypoint:

![image](https://user-images.githubusercontent.com/12444116/169358749-e68504c5-6b8c-4436-aef4-733ebb63a08a.png)

The AI will now move to attack that position!

You can reuse the same waypoint for multiple groups, to have several squads attacking the same position. 

I've now updated my mission to have a company of USSR infantry assaulting a platoon+ of US troops, with Defend waypoints:

![image](https://user-images.githubusercontent.com/12444116/169360507-d9f23724-d064-48a9-8b67-147dbe394c9e.png)

# Ending the Mission
**Extra special thanks to Naizarak, Ex0 and Cunnah for this section!**
We can't just keep playing indefinitely, so we need a way to end the mission. I'm going to have two endings:
1. No OPFOR left in the area around the town.
2. No BLUFOR left in the town.

We're going to be doing this with **triggers** and a little bit of **scripting**.

Firstly, add a new layer called "triggers" for all of your triggers to sit in, and make it the active layer.

## Adding a trigger
To add a blank trigger, we're going to be using a menu. So far, we have been using prefabs for everything - but now we need to create our own trigger with its own scripting. So, in the bottom left hand corner, click on the "Create" button:

![image](https://user-images.githubusercontent.com/12444116/169587263-3de6841b-6603-41ca-8d8a-e99d8462876c.png)

Now, either using the search function or just by scrolling down, we need to drag the SCR_BaseTriggerEntity into the map - this adds a completely blank trigger.

![image](https://user-images.githubusercontent.com/12444116/169587425-a9c4834b-6fa4-47b1-b720-e94d5e74172d.png)

Before we get into the scripting, we need to make our trigger cover the correct area and activate properly. To do this we edit the Object Properties under "Unsorted":

![image](https://user-images.githubusercontent.com/12444116/169587589-b06d8204-6fc6-4359-9412-b8e92f2574ee.png)

For trigger shape type I'm selecting the simplest - a sphere, and then making it 500 wide in the Sphere Radius in order to cover my whole AO. If I tick "Draw Shape" I can see what that covers:

![image](https://user-images.githubusercontent.com/12444116/169587787-0194818a-8618-452b-951b-4f79f8e4db8c.png)

We need to set the activation type to "All Changes" - meaning that it will activate any time the conditions are met, and we need to tick "periodic queries" to tell the trigger that we want it to check automatically. I set the update period to the minimu on 0.1:

![image](https://user-images.githubusercontent.com/12444116/169588121-9225ba94-f60f-4f93-9b7a-12fe1220b227.png)

Ok, now we have our trigger added and are ready to start scripting!

## Scripting the trigger
To add a script to our trigger we firstly need to give it a name. I've called mine Steve (because I've been sat at my computer for a while and am going strange):

![image](https://user-images.githubusercontent.com/12444116/169588382-e8ce0886-7dd5-45c0-9d29-cfda981d87d8.png)

Once you've named the trigger, click on the + on the blue "Script" banner, and select "User Script":

![image](https://user-images.githubusercontent.com/12444116/169588549-09a7e25a-94e5-4b69-bafd-6e5f42f15c15.png)

This should automatically open the script editor, but if it doesn't clikc the "Edit" button:

![image](https://user-images.githubusercontent.com/12444116/169588636-c4bf6523-c38a-4802-841d-0f5fd448eef2.png)

Your screen should now look somethinglike this:

![image](https://user-images.githubusercontent.com/12444116/169588722-0c6864a7-1e5f-4f04-8d9a-403e2584d8a9.png)

Delete the // code here and add the following:

`protected int m_iCount; // keep count of enemies
    
    // Set up the filter
    override bool ScriptedEntityFilterForQuery(IEntity ent) {
        SCR_ChimeraCharacter cc = SCR_ChimeraCharacter.Cast(ent);
        if (!cc) return false; // If the entity is not a person, filter it out
        if (cc.GetFactionKey() != "USSR") return false; // If the entity does not have the Faction key of USSR, filter it out
        if (!IsAlive(cc)) return false; // If the entity is dead, filter it out
        return true; // Otherwise, include it!
    }
    
    override void OnActivate(IEntity ent)
    {
        ++m_iCount; // When activated (i.e. when an alive USSR soldier entity enters), add 1 to the number m_iCount
    }
    
    override void OnDeactivate(IEntity ent)
    {        
        --m_iCount; // When deactivated (i.e. if the soldier leaves or dies) take away 1 to the number m_iCount
        if (m_iCount <= 0) // if m_iCount is now at 0 (or less than 0), run the OnEmptied function below
            OnEmptied();
    }
    
    void OnEmptied()
    {
        SCR_BaseGameMode gameMode = SCR_BaseGameMode.Cast(GetGame().GetGameMode()); // Get the game mode for the end script
        Faction faction = GetGame().GetFactionManager().GetFactionByKey("US"); // Get the winning faction Key
        int usIndex = GetGame().GetFactionManager().GetFactionIndex(faction); // Get the winning faction key's index
        gameMode.EndGameMode(SCR_GameModeEndData.CreateSimple(SCR_GameModeEndData.ENDREASON_EDITOR_FACTION_VICTORY, -1, usIndex)); // End the mission!
    }`

So your script looks like this:

![image](https://user-images.githubusercontent.com/12444116/169589174-574a542e-3a87-4703-8ac2-fb9c3deedea4.png)

Click on Build>Validate Scripts to have the Script Editor check for any errors:

![image](https://user-images.githubusercontent.com/12444116/169589256-f27f668c-d89f-4e16-958d-414eecaaedf2.png)

This will also save your script.

Back on the World Editor, which should still be open in another window, unCheck "Draw Shape" if it is already checked to stop the trigger appearing ingame!

This is our first end condition created. If there are no alive USSR soldiers in the trigger area, the game will end as a US victory.

For my mission, I want a second end condition where the mission will end if there are no alive US soldiers in the trigger area. To do this, I follow the exact same procedure, going to create and adding a blank trigger, changing the properties as above, and adding a "User Script."

However, rather than the script above, I add in this script, which changes all the references to USSR to US, and all the references to the US to USSR:
`protected int m_iCount2; // keep count of enemies
    
    // Set up the filter
    override bool ScriptedEntityFilterForQuery(IEntity ent) {
        SCR_ChimeraCharacter cc = SCR_ChimeraCharacter.Cast(ent);
        if (!cc) return false; // If the entity is not a person, filter it out
        if (cc.GetFactionKey() != "US") return false; // If the entity does not have the Faction key of USSR, filter it out
        if (!IsAlive(cc)) return false; // If the entity is dead, filter it out
        return true; // Otherwise, include it!
    }
    
    override void OnActivate(IEntity ent)
    {
        ++m_iCount2; // When activated (i.e. when an alive USSR soldier entity enters), add 1 to the number m_iCount
    }
    
    override void OnDeactivate(IEntity ent)
    {        
        --m_iCount2; // When deactivated (i.e. if the soldier leaves or dies) take away 1 to the number m_iCount
        if (m_iCount2 <= 0) // if m_iCount is now at 0 (or less than 0), run the OnEmptied function below
            OnEmptied();
    }
    
    void OnEmptied()
    {
        SCR_BaseGameMode gameMode = SCR_BaseGameMode.Cast(GetGame().GetGameMode()); // Get the game mode for the end script
        Faction faction = GetGame().GetFactionManager().GetFactionByKey("USSR"); // Get the winning faction Key
        int ussrIndex = GetGame().GetFactionManager().GetFactionIndex(faction); // Get the winning faction key's index
        gameMode.EndGameMode(SCR_GameModeEndData.CreateSimple(SCR_GameModeEndData.ENDREASON_EDITOR_FACTION_VICTORY, -1, ussrIndex)); // End the mission!
    }`

Now if all the US soldiers are killed and the player is also killed (even though they respawn), the mission will end as a USSR victory.


# Finalising the scenario
We're almost there! There's a few more bits we need to do before we can call this a mission, however.

## MP Managers
The first is to add the additional managers - remember, we're starting from a completely blank slate! Make a new layer called "Managers", and make it your active layer.

The first manager we'll add is the Camera Manager, which sets default camera settings and can be found under ArmaReforger?Prefabs>world>Game. I'm leaving them all as they are:

![image](https://user-images.githubusercontent.com/12444116/169602177-3687e74e-edb8-475e-893d-a982dd1a2082.png)

The next we'll add is the Scripted Chat Entity, which can be found udner ArmaReforger>Prefabs>MP. This sets up the default chat channels, so your players can start to communicate:

![image](https://user-images.githubusercontent.com/12444116/169602384-4b3d8c6d-8975-472f-8350-a831325ea4fe.png)

In the same place we'll find the MPDestructionManager, which handles destruction for multiplayer:

![image](https://user-images.githubusercontent.com/12444116/169602587-5b7fb15d-dcc9-4b93-ae8b-dd27880ed64e.png)

Now the map entity, which is found under ArmaReforger>Prefabs>World>Game. As we're on Everon, lets use the Everon Map Entity:

![image](https://user-images.githubusercontent.com/12444116/169602771-1ea7f0c0-fe3c-4991-a9ba-57fd78aa57ef.png)

In the same location we have the projectile Sounds Manager, where you can edit how far away shots can be heard:

![image](https://user-images.githubusercontent.com/12444116/169602973-54201a2a-9357-48af-bc77-58c917c0052c.png)

In the same location again there is the Time and Weather manager:

![image](https://user-images.githubusercontent.com/12444116/169603198-2a59bffe-b82f-4b52-9589-e6e6b48f7bfd.png)

This manager has a lot more options, most self explanatory, such as the time, the date, how long a day cycle is, how often the weather updates etc.:

![image](https://user-images.githubusercontent.com/12444116/169603405-ebc0da2e-e5c5-4cb8-80a5-7db30dc69a8d.png)



And finally we need to add the Radio Manager, to let our players talk on their radios, which is under ArmAReforger>Prefabs>radio:

![image](https://user-images.githubusercontent.com/12444116/169603129-4583dc16-9cc6-4141-8931-f5d8f9391113.png)

## Editting the Game Mode
The Game Mode we've entered is very basic - you just jump straight into the mission without any chance to pick your loadout. When you respawn, you respawn automatically. This means that we're going to have to edit our game mode.

Before we edit it, we want to make a duplicate copy in our own folders. Open up your System layer, set it as active and right click on the GameMod_Plain1 that we added earlier, selecting "Locate Prefab":

![image](https://user-images.githubusercontent.com/12444116/169605711-329cdc42-b0a4-43df-846a-eb9001da659a.png)

This will take the Resource Browser to the file. We want to duplciate this into our own project folder, so right click on the file in the resource browser (not in the hierarchy), and select "Duplicate to 'MyProject'":

![image](https://user-images.githubusercontent.com/12444116/169605866-880857ac-7543-45e4-8846-4e9d35eed520.png)

Give it a name, I called mine GameMode_Herb_COOP. Now your Resource Browser will show new folders going down to the new GameMode:

![image](https://user-images.githubusercontent.com/12444116/169606039-7653861a-f673-45bc-b18d-715ded2608cf.png)

Make sure your world is saved, then right click on the GameMod in the Resource Browser and select "Edit Prefab(s)":

![image](https://user-images.githubusercontent.com/12444116/169606108-ba25e4b2-8da4-4e13-bbfa-ac5764a98a05.png)

This will open it up in the world editor, and should look like this:

![image](https://user-images.githubusercontent.com/12444116/169606177-0a4b7c74-939f-4a17-8a99-33dbd8577c87.png)

We want to remove the SCR_AutomaticRespawnHandlerComponent, which is automatically loading us in, and replace it with the SCR_RespawnBriefingComponent. Right click on the SCR_automaticRespawnHandlerComponent and select "Delete Component":

![image](https://user-images.githubusercontent.com/12444116/169606414-69025c0e-c11a-4cb8-b05f-d92c05b31c3a.png)

Now click on "Add Component":

![image](https://user-images.githubusercontent.com/12444116/169606586-dc440ac4-e454-44a2-a54a-29be953f22f2.png)

Either by scrolling or using the search bar, find "SCR_RespawnBriefingComponent" and click on it:

![image](https://user-images.githubusercontent.com/12444116/169606895-d71796eb-454d-404c-b256-036f5d357698.png)

Do the same to add "SCR_RespawnMenuHandlerComponent" and "SCR_RespawnTimerComponent":

![image](https://user-images.githubusercontent.com/12444116/169608134-7e29576c-31ba-497a-9922-be1b41011ede.png)


And click "Save":

![image](https://user-images.githubusercontent.com/12444116/169607007-aef85627-e63e-4706-bd93-38474700d69b.png)

Now reopen your mission world by clicking on the open icon:

![image](https://user-images.githubusercontent.com/12444116/169607084-1ec7e715-34d5-4250-b582-c6204f0046a8.png)

When it's open, we need to remove the current GameMode by right clicking it and selecting "Delete":

![image](https://user-images.githubusercontent.com/12444116/169607228-615546ab-258b-4034-bc6a-e854fabd6169.png)

Then find your new GameMode in the Resource Browser, under ProjectName>Prefabs>MP>Modes>Plain:

![image](https://user-images.githubusercontent.com/12444116/169607344-4adb72f2-7a98-413c-8266-0372df655b0f.png)

I want my mission to be a PvE mission with only the US available, so I'm going back to the Faction Manager under the System layer and and unChecking the "Is Playable" option:

![image](https://user-images.githubusercontent.com/12444116/169608978-75ee0194-006a-4ea7-8720-1e3fe46d3be2.png)

# Publishing Your Scenario
To publish your scenario we need to give Reforger some more information about it. Make sure you save your world in the world editor and then close it. Reopen the Enfusion Workbench Resource Browser - this should still be open in another window and will look something like this (with different errors):
![image](https://user-images.githubusercontent.com/12444116/169387621-551434a7-5d63-48ad-b1e6-c73eeb55005c.png)

We need to create a new folder called "Missions" by clicking on the Create button:
![image](https://user-images.githubusercontent.com/12444116/169387747-20ee1ef3-d3bb-40a8-8a11-9b78c7cd899c.png)

Selecting "New Folder" and calling it "Missions":

![image](https://user-images.githubusercontent.com/12444116/169391353-2f4acb2c-9a73-4128-968c-65eb49ecf2dd.png)

Inside the Missions folder click on "Create" again and create a "Config file":

![image](https://user-images.githubusercontent.com/12444116/169392009-b1233698-1884-4405-a3d7-1c9cbb013766.png)

Type in a name (I called mine Herbiie Tutorial Mission), and select SCR_MissionHeader from the list:

![image](https://user-images.githubusercontent.com/12444116/169392372-ba8d040f-8ec9-42c3-8c96-21e03e024d04.png)

Double click on the new .conf file to open the Config Editor view:

![image](https://user-images.githubusercontent.com/12444116/169392609-d8e8f0af-b3e2-481c-82ed-65284eedf675.png)

Click on the ".." by the World field and select the Mission World we created earlier (in the Worlds folder of your project folder):

![image](https://user-images.githubusercontent.com/12444116/169392928-065e2bf1-afb3-4b8d-bd0e-d368b25a5b91.png)

![image](https://user-images.githubusercontent.com/12444116/169393014-8816c570-309e-4fb6-b38d-51dd466bf2a6.png)

Fill out the remaining fields as you like:

![image](https://user-images.githubusercontent.com/12444116/169393739-330941d4-ba6a-40f8-acec-aebbe35a9c21.png)

For the Icon, Loading Screen and Preview Image the defaults are not functional. So, you need to make your own image! Make a JPG that is 576x324 pixels, and save it anywhere. Then go to your project folder and click "Import":

![image](https://user-images.githubusercontent.com/12444116/169402282-cbbb5104-5d58-42b4-862a-a4555bb423fe.png)

Select your image and click "Open", and it will automatically convert to the required .edds file:

![image](https://user-images.githubusercontent.com/12444116/169402383-70579914-9ad8-4258-b39c-9ae92ca521f6.png)

![image](https://user-images.githubusercontent.com/12444116/169402423-23d4eead-1f96-4199-b5dd-830df45ca326.png)

Then to save, click "Workbench" and then select "Save" or "Save All":

![image](https://user-images.githubusercontent.com/12444116/169393903-3bd1e7c6-c30d-4c4e-a5a5-7417adb91e1e.png)

Set the Icon, Loading Screen and Preview Image to be this .edds (it can be different images). The .edds file **must** be in your project folder:

![image](https://user-images.githubusercontent.com/12444116/169402632-22a32397-4d7a-4079-84cf-27c25e902ab0.png)


Now if you close the workbench and open ArmA Reforger, it should appear.

If it doesn't, as mine didn't, have no fear - you can publish your missions as a "Test".

You publish your mission from the Workbench, by clicking on "Workbench" and then "Publish Your Project." You will need to be logged in to a BI account for this:

![image](https://user-images.githubusercontent.com/12444116/169397988-9a436eac-84d0-419c-a65b-b30c22821a82.png)

Fill in all of the fields (screenshots and tags are not required but help!) and set it to the appropriate Visbility. The preview image must be in your project folder:

![image](https://user-images.githubusercontent.com/12444116/169403041-46b6e361-16cf-4b2c-aca5-e5ae90dfcee5.png)

You then need to "Bundle" your project before it uploads by clicking the "Bundle" button":

![image](https://user-images.githubusercontent.com/12444116/169403076-2ca71a7d-c8ea-4501-acc5-93a53dc6d820.png)

If it works you will get this screen, yay:

![image](https://user-images.githubusercontent.com/12444116/169403258-858eef1a-68c5-4189-b4bd-837e623ccfa4.png)

Then click "Publish", and your mission will upload to the workshop! If you uploaded as "Test" you will have to select the "Test Mods" selection in the filters:

![image](https://user-images.githubusercontent.com/12444116/169403654-ea6b8690-76c4-48ea-a5ac-6adb35e59e12.png)


**This is as far I have worked things out**


