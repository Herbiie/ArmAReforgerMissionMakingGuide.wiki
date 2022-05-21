# Adding Players
Right now we'll be adding respawning players that go through a spawn points. **I'm looking into whether or not more traditional slot screens are available.**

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

We'll have to force a faction, otherwise if we try to preview it won't know what to spawn us as and will stick us in the ocean. Navigate back to the System layer and click on the GameMode_Plain1:

![image](https://user-images.githubusercontent.com/12444116/169351985-7bddf951-88b7-4be6-b675-d53bb7fc9fb6.png)

On Object Properties at the right, click on the component "SCR_AutomaticRespawnHandlerComponent":

![image](https://user-images.githubusercontent.com/12444116/169352156-c7a819c8-7303-4d6f-9cc5-b8c95116c228.png)

Then select Forced Faction as the US (you can also force a loadout, otherwise you'll be randomly assigned one of the US loadouts). **We will be changing this later on - it's only for testing purposes at the moment!**:

![image](https://user-images.githubusercontent.com/12444116/169352284-adfe5afd-0bbc-477a-80d2-d0f0a2be1316.png)

**If you get a -1, try saving the world and reopening it, or even just clicking on a different object then clicking back on. Alternatively you can use numbers from an array - so in this case the US is 0 and the USSR 1, as the US is the first faction in the Faction Manager**

Exciting times - at this point you can actually join the game! Click on the green "Play" icon to spawn in!
![image](https://user-images.githubusercontent.com/12444116/169351499-04f09e09-93ed-4c44-b8da-d7807a071c96.png)


![image](https://user-images.githubusercontent.com/12444116/169352393-0562edb3-8b36-4656-aee2-a5beeeb99660.png)

Press "Escape" on your keyboard to return to the editor.

# Adding AI
Now we need some people to shoot...

## Adding AI World
Before we add any AI groups, however, we need to add what's called an "AI World." This is basically activating the AI - I suspect there's some clever functionality to this to allow modding of AI behaviour, but for now we'll go with the default prefab.

Firstly, change your active layer back to system. Then navigate in the Resource Browser to ArmAReforger>Prefabs>AI and drag "SCR_AIWorld.et" into the map:
![image](https://user-images.githubusercontent.com/12444116/169353163-b197b471-6d68-465f-ad2a-bc49b933db5e.png)

Now we've done this, we need to add a Navmesh. This tells the AI where it can move. Click on the SCR_AIWorld_1 and select "NavmeshWorldComponent" from the Object Properties:

![image](https://user-images.githubusercontent.com/12444116/169353529-4e5c3a93-ae19-4c2f-8acd-2a3eb474b2a1.png)

Then click the ... next to Navmesh file:

![image](https://user-images.githubusercontent.com/12444116/169353679-7763e96c-77ba-4669-a6e3-35f8fa8721b2.png)

The one I've been using has been ArmAReforger>Worlds>MP>CTI_Campaign_Eden.nmn:

![image](https://user-images.githubusercontent.com/12444116/169353834-da2b7bf6-4e99-49b0-9d73-70d353342b1f.png)

And click OK. Now your AI will know where they can walk! If you want vehicles, you can Enable the second NavmeshWorldComponent and add the vehicle NavMesh file. **N.B. the AI currently cannot drive in Reforger - but when they can you will need this second NavMesh.**

## Adding an AI Group
Once again we'll be using one of the prefab groups, but I will be showing you how to add new soldiers. Adding a base group just means you'll have to add all of the soldiers manually!

Firstly, set OPFOR as your active layer. Then, in the Resource Browser, navigate to ArmAReforger>Prefabs>Groups>OPFOR, and select which group you want to spawn - I'll be going with "Group_USSR_MachineGunTeam.et":
![image](https://user-images.githubusercontent.com/12444116/169354357-04071a47-27c2-4e55-ac66-f2021d92fa84.png)

Whereever you drag this object, the group will spawn (so long as you have ticked the "Spawn Immediately" box, which is on be default). However, my group is a little small, so I want to add a couple of soldiers! **Make sure the group isn't underground or in the middle of the air, otherwise they won't spawn. The Snap to Ground option is useful for this.**

This is done by going on the Object Properties and clicking the + symbol next to Unit Prefab Slots:

![image](https://user-images.githubusercontent.com/12444116/169354607-132624ea-eca2-4342-83fa-1052f7df073a.png)

Once you've clicked the +, it'll add an empty slot. You need to tell the tool which character you want to use, so click the .. symbol on the 2 row:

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
To add a blank trigger, we're going to be using a new menu! So far, we have been using prefabs for everything - but now we need to create our own trigger with its own scripting. So, in the bottom left hand corner, click on the "Create" button:

![image](https://user-images.githubusercontent.com/12444116/169587263-3de6841b-6603-41ca-8d8a-e99d8462876c.png)

Now, either using the search function or just by scrolling down, we need to drag the SCR_BaseTriggerEntity into the map - this adds a completely blank trigger.

![image](https://user-images.githubusercontent.com/12444116/169587425-a9c4834b-6fa4-47b1-b720-e94d5e74172d.png)

Before we get into the scripting, we need to make our trigger cover the correct area and activate properly. To do this we edit the Object Properties under "Unsorted":

![image](https://user-images.githubusercontent.com/12444116/169587589-b06d8204-6fc6-4359-9412-b8e92f2574ee.png)

For trigger shape type I'm selecting the simplest - a sphere, and then making it 500 wide in the Sphere Radius in order to cover my whole AO. If I tick "Draw Shape" I can see what that covers (but this will also appear ingame):

![image](https://user-images.githubusercontent.com/12444116/169587787-0194818a-8618-452b-951b-4f79f8e4db8c.png)

We need to set the activation type to "All Changes" - meaning that it will activate any time the conditions are met, and we need to tick "periodic queries" to tell the trigger that we want it to check automatically. I set the update period to the minimum of 0.1:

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

Delete the // code here and add the following (the wiki code thing is refusing to work):

// Keep count of enemies

protected int m_iCount;

// Set up the filter	

override bool ScriptedEntityFilterForQuery(IEntity ent) {
SCR_ChimeraCharacter cc = SCR_ChimeraCharacter.Cast(ent); // Set the variable cc as the entity that has entered the trigger (which is ent) but only if it is an SCR_ChimeraCharacter
if (!cc) return false; // If the entity is not a person, cc will not be set, so filter this entity out
if (cc.GetFactionKey() != "USSR") return false; // If the entity is not on the USSR faction, filter it out
if (!IsAlive(cc)) return false; // If the entity is dead, filter it out
return true;
}
	
// This is an existing event function
override void OnActivate(IEntity ent)
{
++m_iCount; // When activated (by a USSR soldier moving or spawning in), add 1 to the number m_iCount
}

// This is an existing event function	
override void OnDeactivate(IEntity ent)
{	    
--m_iCount; // When deactivated (if the soldier moves out or dies), minus 1 from the number m_iCount
if (m_iCount <= 0) 
OnEmptied(); // If m_iCount is 0 (i.e. the trigger is clear) run the onEmptied function
}

// Set the function OnEmptied
void OnEmptied()
{
SCR_BaseGameMode gameMode = SCR_BaseGameMode.Cast(GetGame().GetGameMode()); // Get the Game Mode
Faction faction = GetGame().GetFactionManager().GetFactionByKey("US"); // Get the faction for US
int usIndex = GetGame().GetFactionManager().GetFactionIndex(faction); // Find the faction index number of the faction above
gameMode.EndGameMode(SCR_GameModeEndData.CreateSimple(SCR_GameModeEndData.ENDREASON_EDITOR_FACTION_VICTORY, -1, usIndex)); // End the game as a victory for the US
}

So your script looks like this:

![image](https://user-images.githubusercontent.com/12444116/169589174-574a542e-3a87-4703-8ac2-fb9c3deedea4.png)

Click on Build>Validate Scripts to have the Script Editor check for any errors:

![image](https://user-images.githubusercontent.com/12444116/169589256-f27f668c-d89f-4e16-958d-414eecaaedf2.png)

This will also save your script.

Back on the World Editor, which should still be open in another window, unCheck "Draw Shape" if it is already checked to stop the trigger appearing ingame!

This is our first end condition created. If there are no alive USSR soldiers in the trigger area, the game will end as a US victory.

For my mission, I want a second end condition where the mission will end if there are no alive US soldiers in the trigger area. To do this, I follow the exact same procedure, going to create and adding a blank trigger, changing the properties as above, and adding a "User Script."

However, rather than the script above, I add in this script, which changes all the references to USSR to US, and all the references to the US to USSR:

protected int m_iCount2; // keep count of enemies
    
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
    }

Now if all the US soldiers are killed and the player is also killed (even though they respawn), the mission will end as a USSR victory.