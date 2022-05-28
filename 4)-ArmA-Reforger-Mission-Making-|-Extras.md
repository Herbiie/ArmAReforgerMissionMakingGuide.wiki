Pages 1, 2 and 3 give you a basic tutorial on getting from nothing to a functioning COOP mission. This page will give additional details about specific points to add in addition to the basic COOP mission.

# Tasks
For this section of the tutorial I've moved from my example mission to a smaller mission that's pretty much the same except smaller - just two enemy on a defend waypoint. There's also no "End Game" trigger.

I'll now go through adding a "Seize" task to take control of the area defended by the AI. I have no idea if this is the best way, but it worked in the editor!

## Creating a COOP task manager
There's probably a better way of doing this, but the way I found to add working tasks to a COOP mission was using some scripting made by Ex0. To make tasks for a PvP mission, I think that doing two task managers, one with a US target faction and one with a USSR target facion would work - but I haven't tested this.

Firstly go to the default Workbench screen, and make a folder called "Scripts", within that "Game" and within that "Tasks":

![image](https://user-images.githubusercontent.com/12444116/170513369-3b460fcd-e70b-4a76-a7bb-f9a06f0b2813.png)


Inside tasks click on "Create" and select "Script":

![image](https://user-images.githubusercontent.com/12444116/170513446-3e81e3e5-bff1-4da6-a3e4-d82978634bcf.png)

I called mine SCR_HerbTaskManager:

![image](https://user-images.githubusercontent.com/12444116/170513750-5e50eba5-905f-455c-998e-3520ae739c5f.png)

Open the script and copy in the script found [here](https://pastebin.com/e4n0WamK).

**replace all references to SCR_HerbTaskManager to match your filename, and SCR_HerbTaskManagerClass to be YourFileNameClass.**

This script essentially adds to the base task manager, to allow us to tell the manager more easily whcih faction to assign tasks to, and to handle players joining automatically. This was written by Ex0!

Validate this script to make sure it's copied correctly.

Open up your world in the world editor, and in your system layer (or equivilant) click on "create" and find your new script:

![image](https://user-images.githubusercontent.com/12444116/170516796-58bf2b15-f153-4b79-b281-fa50f536d523.png)

This has added a completely blank task manager - this won't work as it is! You can type in the assigned faction where it says "Assigned Faction" in the Object Properties, if your COOP mission is not US or if it's a PvP.

We need to add a few components to your the script. In the resource browser navigate to ArmAReforger>Prefabs>MP>Managers>Tasks, and drag the file "TaskManagerComponent.ct" into your components:

![image](https://user-images.githubusercontent.com/12444116/170517447-d7cb10b9-05d5-4ec6-971f-3468e76b1ef9.png)

Next click "Add Component" and find SCR_UITaskManagerComponent.c and click on it to add it:

![image](https://user-images.githubusercontent.com/12444116/170517818-2b4d2638-ef51-40f8-87d5-c15826d508f7.png)

Finally do the same and add RplComponent:

![image](https://user-images.githubusercontent.com/12444116/170517946-58a8dc31-79a7-4e20-b3d4-3c11ad442c8b.png)

Now we need to tell the Task Manager which types of task it supports. DO this by clicking ont he + next to Supported Task Types and selecting from the list. 

![image](https://user-images.githubusercontent.com/12444116/170518349-4b65aca6-34fd-4eb9-a565-fe8500777ed6.png)

I've added the last 7, as these are the prefabbed ones in the editor:

![image](https://user-images.githubusercontent.com/12444116/170518511-f0ef1e8b-ead3-4088-8502-2aed51548ed1.png)

OK, this is our task manager almost ready to go!

## Adding a task
There are a number of prefabbed tasks already in the tools, so we'll add one of them. The one you're most likely to use is "Seize", which can be used when attacking an area.

The prefabbed tasks are found in the Resource Browser under Prefabs>tasks:

![image](https://user-images.githubusercontent.com/12444116/170518878-05a34a32-9efa-4adf-b720-42c7878dd442.png)

There are currently 7 working generic tasks, with an 8th "Neutralize" saying it's WIP. The 7 are:
* Defend
* Evacuate
* Move
* Refuel
* Requested
* Seize
* Transport

For this tutorial I'm just going to go through the Seize task. Drag this entity onto the map, where you want the task objective to be:

![image](https://user-images.githubusercontent.com/12444116/170519301-33d22d46-6ed0-4529-8625-054ce0105cbb.png)

You'll notice in the Hierarchy that this has added a second entity underneath it:

![image](https://user-images.githubusercontent.com/12444116/170519665-514115a3-c310-49b4-9142-8cbd08a8e634.png)

The first one is the task itself, the second is a linked trigger.

Firstly, name the task, I've called this one Tom:

![image](https://user-images.githubusercontent.com/12444116/170519841-604ec356-735c-47d5-b0b3-6c3c1b748c80.png)

Add a name and description - these will appear in the Objectives menu (you can use <br/> for new lines). You can also set if there are notification when assigned or unassigned:

![image](https://user-images.githubusercontent.com/12444116/170520055-8ee12c98-ae13-464d-91ff-94cc06a25e21.png)

Then open the trigger entity from the hierarchy:

![image](https://user-images.githubusercontent.com/12444116/170520235-eb52e4d1-00ee-4d1d-87be-9e0867a08941.png)

You can edit the size and shape of the area to be seized here. You'll also note two new categories, Faction Trigger and Faction Control Trigger:

![image](https://user-images.githubusercontent.com/12444116/170520991-b11c82be-7854-4ed8-b336-c59130080c57.png)

If the task is for the US side, set Owner Faction Key to US. The Friendly Ratio limit is the % limit for how many enemies are allowed to remain. The default, "Equals to 1.000" means that there can be no enemy in the area, and must be at least one friendly to succeed. If set to "More than 0.75", then if there was 1 enemy in the area there would need to be 4 friendlies, so that more than 75% of units in the area are friendly. I've left this to Equals to 1.000:

![image](https://user-images.githubusercontent.com/12444116/170521666-b893cff7-c1f9-4d67-b4ba-8680f7a952c1.png)

Finally we need to tell our Task Manager to add this task, so go back to the task manager, and under TaskManager: COOP in the Object Properties, click on the + icon and type in the name of the task:

![image](https://user-images.githubusercontent.com/12444116/170521834-3fcc5243-b99e-44a1-aac7-9242a273a6f4.png)

Your task is now complete! Tasks will be added to the objective menu in reverse order.

## Ending the mission when task is complete
So maybe we have a series on tasks and on one of them you want the mission to end. For the three prefabbed tasks with triggers, this is easy, go to the trigger entity, give it a name and click on the + next to Script, and select "OnActivate":

![image](https://user-images.githubusercontent.com/12444116/170525462-a7cb6a0d-4c4f-4781-8e30-49a040f60ece.png)

And use this code to complete the trigger and then end the mission:

`super.OnActivate(ent); // Run the rest of the function that we're overwriting so the task still gets completed
SCR_BaseGameMode gameMode = SCR_BaseGameMode.Cast(GetGame().GetGameMode()); // Get the GameMode
Faction faction = GetGame().GetFactionManager().GetFactionByKey("US"); // Find the US faction
int usIndex = GetGame().GetFactionManager().GetFactionIndex(faction); // Find the Index number for the US faction
gameMode.EndGameMode(SCR_GameModeEndData.CreateSimple(SCR_GameModeEndData.ENDREASON_EDITOR_FACTION_VICTORY, -1, usIndex)); // End the game as a US victory`

## Ending the task via script
You can add the following script to end a task remotely. This means you could end a BaseTask with more than one trigger using OnActivation or OnDeactivation (you would need to add BaseTask to the supported task types in the task manager):

`SCR_TriggerTask task = SCR_TriggerTask.Cast(GetWorld().FindEntityByName("YOURTASKNAME"));
        GetTaskManager().FinishTask(task);`

# Making a Mobile Respawn point
Making a mobile respawn point is exceptionally simple.

Firstly place a vehicle from the vehicle prefabs (ArmaReforger>Prefabs>Vehicles>Wheeled) and place a spawn point.

Then in the hierarchy drag the spawnpointe entity onto the vehicle, so that the vehicle becomes the spawn point's parent entity:

![image](https://user-images.githubusercontent.com/12444116/170818722-7beda6e9-70e2-497b-bba5-e4a7659fc797.png)

![image](https://user-images.githubusercontent.com/12444116/170818726-6d5bda7f-7cd9-4934-813e-717a9fcd62bf.png)

And that's literally it, the spawn point is now attached to the vehicle and will move when the vehicle moves, at whatever offset it currently is at (so if the spawn point is at the back of the vehicle, players will respawn at the back of the vehicle).

# Creating Custom Loadouts
To create a custom loadout we need to first make the loadout as a "Character" and then add that character to the Loadout Manager.

## Creating a New Loadout
To easiest way to create a new loadout is to add either the closest matching prefab character and edit it or to add a base character and build them from scratch. For this tutorial I'll do the more complex building off of the base US character. For a USSR or FIA character, duplicate from that base character,

### Duplicate Base Character
In either your world editor or the workbench navigate to ArmaReforge>Prefabs>Characters>Factions>BLUFOR>US_Army, right click on the Character_US_Base.et and select "Duplicate to PROJECTNAME":

![image](https://user-images.githubusercontent.com/12444116/170821750-0a12af1c-93e6-46f7-bf75-bcf0130a83ce.png)

Give it an appropriate name, I've called mine "Character_US_Rifleman_Herb.et". Right click on this and select "Edit Prefab(s)":

![image](https://user-images.githubusercontent.com/12444116/170821780-37a38e0a-055c-42aa-9c17-b92da1e05979.png)

Your screen should look something like this, and we're ready to edit the loadout:

![image](https://user-images.githubusercontent.com/12444116/170821808-84d07199-f550-4417-bf69-933d3e492e86.png)


### Changing Clothing/Vest/Helmet
To edit the look of our soldier, go to the Object Properties and find "BaseLoadoutManagerComponent":

![image](https://user-images.githubusercontent.com/12444116/170821936-094a0567-44ec-4fc5-9863-e4574b59399b.png)

All of the premade equipment can be found under ArmaReforger>Prefabs>Characters, with headgear found in headgear, footwear in footwear etc.

In order to swap the helmet for a new one, open the Helmet category and click on the .. under prefab:

![image](https://user-images.githubusercontent.com/12444116/170822020-53a4dac5-a23e-4df9-a40d-54e7b246cea1.png)

and select which helmet you want - I've added the helmet with goggles:

![image](https://user-images.githubusercontent.com/12444116/170822036-da5a3125-6f94-4246-810f-e6a6f8108696.png)

Now when you click "OK" the example character will have the new helmet:

![image](https://user-images.githubusercontent.com/12444116/170822050-aa8f59cb-2527-41b5-b58b-2581ef45a1a5.png)

Backpacks are found under ArmaReforger>Prefabs>Items>Equipment>Backpacks.

### Adding weapons
Adding weapons is similar. In the Object Properties you have three CharacterWeaponSlotComponents. By clicking on these you can see if they are primary or secondary weapons (secondary weapons being sidearms such as pistols). Weapon Slot Index 0 is your first primary weapon (such as a rifle) and Weapon Slot Index 1 is your second primary weapon (such as an RPF).

![image](https://user-images.githubusercontent.com/12444116/170822203-15ccc607-e0a2-4553-b647-a2e9fc8fbded.png)


To add a weapon, click on the .. under "Weapon Template":

![image](https://user-images.githubusercontent.com/12444116/170822216-2b630b9f-d911-4f06-9972-2998731634a1.png)

Weapon prefabs are found under ArmaReforger>Prefabs>Weapons. I've added Rifle_M16A2 to mine:

![image](https://user-images.githubusercontent.com/12444116/170822253-a0d285bd-eaaa-4a71-a649-608c78be8e84.png)

Your character should now be holding the weapon you selected:

![image](https://user-images.githubusercontent.com/12444116/170822278-e4a0842d-b795-49cb-a739-c24d3772cf2c.png)

Change the Weapon Type to "Rifle" (or the appropriate for what you have added):

![image](https://user-images.githubusercontent.com/12444116/170822315-3745998e-2d7b-499b-a6f8-674df1ef29fa.png)

### Adding equipment to inventory
To add equipment such as bandages, magazines and grenades to the character inventory, go to SCR_InventoryStorageManagerComponent in the Object Properties:

![image](https://user-images.githubusercontent.com/12444116/170822388-7288019b-3eee-4c41-ab75-b03487f8fa3f.png)

The base character already has a field dressing, compass, flashlight (TORCH), map and radio in their trousers. To add more items click on the + icon next to "Prefabs To Spawn" (I'm not sure of the purpose of having the trousers as two seperate categories, one for each pokect??):

![image](https://user-images.githubusercontent.com/12444116/170822499-c0bca173-3941-4773-911e-b328307f90b6.png)

Then click on the .. next to the new row:

![image](https://user-images.githubusercontent.com/12444116/170822528-4ed74adb-c797-4113-a9f9-b89090db59f4.png)


Items such as field dressings are found under ArmaReforger>Prfabs>Items, whereas ammunition is found under ArmaReforger>Prefabs>Weapons>Magazines (**NOT Ammo**)and grenades under ArmaReforger>Prefabs>Weapons>Grenades:

![image](https://user-images.githubusercontent.com/12444116/170823744-a1b5f64d-65e6-4791-a4ff-f257739e09c0.png)


If you want to add the same item again, add a new row, then click on the row of the item you want to copy (but not in the text field), and select "Copy Value":

![image](https://user-images.githubusercontent.com/12444116/170823754-b0af1bdd-58cd-4ea2-86aa-99a1d8ad8eeb.png)


Then right click on the new row and select "Paste Value":

![image](https://user-images.githubusercontent.com/12444116/170822677-8231720f-935f-4002-a1c6-e0461fa62d18.png)

To add a new target storage, such as the vest, click on the + next to "Initial Inventory Items":

![image](https://user-images.githubusercontent.com/12444116/170822732-40e3f251-319b-4e8c-a644-18470ff3a513.png)

Then in the new ItemsInitConfigurationItem, select the new target storeage from the dropdown:

![image](https://user-images.githubusercontent.com/12444116/170823376-2bd9b07f-dc2c-4e56-bc67-2260caed8084.png)

Then add the items you want in this storeage in the same way:

![image](https://user-images.githubusercontent.com/12444116/170823801-d24c9f1f-ff1a-42a5-9290-0521082da52a.png)


## Adding the loadouts to the loadout manager
Make sure you save your character and then reopen your world. Find your loadout manager (or add a new base loadout manager), then press the "+" icon next to Player Loadouts:

![image](https://user-images.githubusercontent.com/12444116/170822895-7a895b3f-a690-4dec-a687-c3b50b465915.png)

Select "SCR_FactionPlayerLoadout":

![image](https://user-images.githubusercontent.com/12444116/170823114-270da298-dbf3-45dd-9f32-da6b29178b5f.png)


Give it a name then select the .. next to Loadout Resource:

![image](https://user-images.githubusercontent.com/12444116/170823260-5bc366d3-3672-484a-8d37-67664ff21b88.png)


And select your character from your project folder:

![image](https://user-images.githubusercontent.com/12444116/170822955-39af9820-d64a-4e46-8d42-0a1ecda4eee8.png)

You can also add a "Loadout Image", which will appear next to the loadout name in the Respawn Menu. These need to be .edds files and there are defaults in the ArmaReforger folders:

![image](https://user-images.githubusercontent.com/12444116/170823284-9c23f12e-613a-4ee7-a4bc-747817087bfd.png)


Finally select which faction the loadout is for:

![image](https://user-images.githubusercontent.com/12444116/170823299-225a7f5e-b364-4b4a-9521-74a8c6c7ea04.png)

I still get a white box next to the name (working on it):

![image](https://user-images.githubusercontent.com/12444116/170823454-8065961b-bce4-43f4-849a-9505948c792e.png)


