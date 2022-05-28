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

