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

# Ending the Mission [IGNORE THIS FOR NOW IT DOESN'T WORK :(]
We can't just keep playing indefinitely, so we need a way to end the mission. I'm going to have three endings:
1. No OPFOR left in the area around the town.
2. No BLUFOR left in the town.

We're going to be doing this with **triggers** and a little bit of **scripting**.

Firstly, add a new layer called "triggers" for all of your triggers to sit in, and make it the active layer.

## Adding a trigger
We'll be using a prefab base trigger that we add a script to. Navigate in the Resource Browser to ArmaReforger>Prefabs>MP>Campaign and drag the CampaignBuildingTriggerEntity.et into the game:

![image](https://user-images.githubusercontent.com/12444116/169536204-9303ff44-dd73-474f-b095-0e513c60e1f3.png)

The trigger are for this is quite small, but change it to 120 and you should have a big red sphere:

![image](https://user-images.githubusercontent.com/12444116/169536308-8b1f49db-2273-44cf-9913-5604c02cd5d9.png)

At the moment I haven't experimented with changing the shape type and have just kept it to a Sphere. The Sphere radius determines the size of the sphere, I've set mine to 500 because I want it to include the town and the surrounding area. Currently, the trigger won't activate, so we need to fill in some bits.

Trigger Activation Type determines how it will be triggered - I'm just setting this to "All changes" for now, which seems to function more like a traditional trigger.

Next we need to tell it how often to check, so tick the box next to "Periodic Queries." The update period is in seconds (I believe), so I have that at 0.1.

Now finally we're onto the filters - this is telling the game what to trigger. At the moment it is set to "ChimeraCharacter", meaning that it is triggered by any character whether player or AI, OPFOR or BLUFOR:

![image](https://user-images.githubusercontent.com/12444116/169537691-3c65b52d-5a28-4416-b6a3-e97cf5ceec4f.png)

### Adding "No USSR in area" End Game Trigger
For this trigger I want it only to activate for OpFor, so I'm changing the Class Filter to the Base Character Class for the USSR, which is "{5346CF7E39A65A6B}Prefabs/Characters/Factions/OPFOR/USSR_Army/Character_USSR_Base". I found this under Arma>Reforger>Prefabs>Characters>Factions>OPFOR>USSR_Army, then right clicking "Copy Resource Name(S)" and deleting the .et:

![image](https://user-images.githubusercontent.com/12444116/169547311-1e635693-5943-432c-abf2-84b9269df021.png)


 So I type this into the "Class Filter" field:

![image](https://user-images.githubusercontent.com/12444116/169538150-1bced2b9-f7d4-4b64-817f-44fcaa9e277f.png)

Now the trigger will activate when it finds any USSR soldiers in it, and deactivate when there are no USSR soldiers in it. I'll be adding an "onDeactivation" script to end the game when there are no USSR soldiers in the trigger area.

To do this I first need to name the trigger, I've just called it "Trigger1":

![image](https://user-images.githubusercontent.com/12444116/169538661-4701d230-f067-48b1-9705-3317f5594825.png)

Then click on the + symbol on the blue "Script" header, and select "OnDeactivate" from the list:

![image](https://user-images.githubusercontent.com/12444116/169538834-7b5873c5-78a9-41c8-8d2f-b7c3fffa202e.png)

This will automatically open the Script Editor - the World Editor will still be open in another window. Your screen should now look like this:

![image](https://user-images.githubusercontent.com/12444116/169538956-a7b6b6ea-fbfa-4e5b-9e4e-29e549cfe883.png)

Replace the "/* code here*/" with the following code:

`SCR_BaseGameMode gameMode = SCR_BaseGameMode.Cast(GetGame().GetGameMode());
Faction faction = GetGame().GetFactionManager().GetFactionByKey("US");
int usIndex = GetGame().GetFactionManager().GetFactionIndex(faction);
gameMode.EndGameMode(SCR_GameModeEndData.CreateSimple(SCR_GameModeEndData.ENDREASON_EDITOR_FACTION_VICTORY, -1, usIndex));`

This script essentially works like this:
The first line finds what the Game Mode is called and saves this to a variable "gameMode".
The second line finds out which faction is US and saves this to a variable "faction".
The third line finds what the faction index of the "faction" variable is and saves this as "usIndex".
The fourth line tells the game to end the mission as a victory for the faction at "usIndex", which is the US/

![image](https://user-images.githubusercontent.com/12444116/169539556-29f8cda2-6f78-48bb-b4e2-15998e0d9056.png)


Before we save we can "validate" the script in the script editor, essentially asking the editor to check for any script errors (rather than having to load the game and catch the big black box of doom or check the logs as before!). Click on Build?Validate Scripts:

![image](https://user-images.githubusercontent.com/12444116/169539788-e7af7b37-f93f-429d-abbe-7b6b1e222cba.png)

If the script works you should get this pop up:

![image](https://user-images.githubusercontent.com/12444116/169539864-69774859-e745-447d-b2e5-93fa770a5f58.png)

Use this validation method to save your scripts and ensure there are no errors.

Back on the World Editor, the mission should now end when there are no USSR soldiers in the big red circle.

One final point is that the trigger is currently "Drawn" - meaning it is visible ingame! Disable this by going back on the Trigger Object in the World Editor and unChecked the "Draw Shape" button:

![image](https://user-images.githubusercontent.com/12444116/169540131-e70efa4f-897f-4d55-91ec-5bcea5d3d8e9.png)

The big red circle will now disappear.

### Adding "No US in area" End Game Trigger
We can also lose this battle! Add another trigger and repeat the steps above (Trigger Activation Type, Periodic Queries, Update Period). However, in Class Filter, instead of "Character_USSR_Base" type in "{836E7E39AAC5888B}Prefabs/Characters/Factions/BLUFOR/US_Army/Character_US_Base":

![image](https://user-images.githubusercontent.com/12444116/169540791-fa619b17-9b39-47a6-8260-90bccf21f394.png)

Name this trigger again and add the onDeactivate script as above. If the script editor doesn't automatically open,click the "Edit" button nex to the script:

![image](https://user-images.githubusercontent.com/12444116/169540961-2bba229c-4aca-40ba-840a-c1bceda8db8b.png)

And the code we are adding is:
`SCR_BaseGameMode gameMode = SCR_BaseGameMode.Cast(GetGame().GetGameMode());
Faction faction = GetGame().GetFactionManager().GetFactionByKey("USSR");
int ussrIndex = GetGame().GetFactionManager().GetFactionIndex(faction);
gameMode.EndGameMode(SCR_GameModeEndData.CreateSimple(SCR_GameModeEndData.ENDREASON_EDITOR_FACTION_VICTORY, -1, ussrIndex));`

This is the same as the code above, however has USSR instead of US.

![image](https://user-images.githubusercontent.com/12444116/169541174-97fa80e0-098a-4601-9e59-7fb7b8a49fe3.png)

Back on the world editor, unCheck the "Draw Shape" as before.

Now your mission should end if there are no USSR troops near the town as a US victory, or if there are no US troops in the town as a USSR victory.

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


