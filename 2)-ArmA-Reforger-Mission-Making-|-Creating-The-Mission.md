# Hierarchy
The Arma Reforger Scenario uses Areas, Layers and Slots to organise the framework. This is because the Scenario Framework is based around the Combat Operations scenario, with different areas spawning different missions (or layers) randomly. They can also be used to make tasks and units be created dyanmically - however for this guide we will just be using their basic functionality.

* Areas - This is the top level in the hierarchy, and is best thought of as each 'Part' of the mission being a different area. Say your scenario had two different missions each on either side of the island, you could have these as two seperate areas.
* Layers - This is the middle level of the hierachy, sitting under the Areas. Each Task will be a layer, and you can have layers for spawning different AI groups in.
* Slot - This is the lowest level of the hierarchy and actually spawns in different units.

Whilst it's a tad overkill for this simple scenario, it is this hierarchy system that enables more dyanmic missions, as areas, layers and slots can be spawned in randomly or on certain conditions.

# Adding Players

Right now, if you were to follow that serial liar the Game Mode Setup Wizard and just hit 'Play', you'd not actually be able to spawn in anywhere. So we need to add a spawn point for your players to spawn in at.

## Change Active Layer
Firstly, for neatness, we need to change the active layer from System to Phase0. Do this by right clicking the Phase0 Layer and clicking "Set as active":

<img alt="image" src="https://github.com/user-attachments/assets/988c58c3-361e-49ef-8d46-d88bd6d47f67" />

You can also use this menu to 'Lock' layers and make sure you don't accidentally delete anything when they are finished.

## Adding the Hierarchy

Now we need to add a hierarchy for our Phase 0 spawn point. In the Resource Browser at the bottom, Navigate to ArmaReforger>Prefabs>Systems>ScenarioFramework>Components:

<img alt="image" src="https://github.com/user-attachments/assets/080305ff-9377-4ed7-848a-d72bd4417a1a" />

It's worth favouriting this location by pressing the blue star, as you'll be using it a lot:

<img alt="image" src="https://github.com/user-attachments/assets/7902ca6a-e93c-46a4-924f-c79fa57a4e16" />

Click and drag the Area.Et onto the map, where you want your player spawnpoint to be:

<img alt="image" src="https://github.com/user-attachments/assets/a36b4aed-0d1c-4ae6-abc5-846aa6582850" />

Rename this entity to be 'Phase0Area', at the top right under Object Properties

<img alt="image" src="https://github.com/user-attachments/assets/65fec08c-0d5b-42ac-b1a9-bca2636b4dc8" />

Next to Area.et in the Resource Browser, you will see Layer.et. Click and drag this onto the Phase0Area entity in the Hierarchy:

<img alt="image" src="https://github.com/user-attachments/assets/ad5da934-c587-4e01-8cda-244a71c6b68a" />

And rename this layer 'Phase0Layer':

<img alt="image" src="https://github.com/user-attachments/assets/b41f8c8f-8827-4de0-906a-cdf3111ce7fb" />

## Adding a Spawn Point

Now that we have the Area and Layer set up, we can start adding slots to actually spawn things in. Find slot.et in the Resource Browser, in the same location of ArmaReforger>Prefabs>Systems>ScenarioFramework>Components and drag it onto Phase0Layer:

<img alt="image" src="https://github.com/user-attachments/assets/b713e3c3-699a-4b0f-8155-683d4ae8c7aa" />

And rename this slot to be Spawn1Slot:

<img alt="image" src="https://github.com/user-attachments/assets/587192af-3c63-4ca0-b9c5-57ff813f9876" />

Under Spawn1Slot click on the component SCR_ScenarioFrameworkSlotBase:

<img alt="image" src="https://github.com/user-attachments/assets/5b0b4d7f-9a0b-4d35-b882-d339f057e1b1" />

There are a number of settings under this component, but the one we are interested in is the Object to Spawn - the setting that tells the slot what it should be spawning in. Click on the '..' next to Object to Spawn:

<img alt="image" src="https://github.com/user-attachments/assets/feb52d6d-8037-49d5-8676-702c98b7792e" />


Navigate to ArmaReforger>Prefabs>MP>Spawning and select SpawnPoint_US.et, then click OK:

<img alt="image" src="https://github.com/user-attachments/assets/0f4ecff2-e7e8-43b8-92f3-f4f139e44f40" />

NOW, and not a moment before, you can 'Give it a try and hit that Play button'!

<img alt="image" src="https://github.com/user-attachments/assets/85c59d47-5fc8-4677-beaf-9bc545588445" />

You will spawn with a random loadout at the spawn location:

<img  alt="image" src="https://github.com/user-attachments/assets/a49efecf-a084-4dbd-a99e-20a66da423e0" />

If you're in full screen preview (rather than in the view port), then the quickest way back to the editor is to alt-F4, if you're in the view port then at the moment I've just been going through the menu to quit Reforger. There may be a quicker way...

## Adding a Map Marker

Once you've loaded it, the marker for your spawn point disappears. To assist players with navigation, you can add a marker to your spawn point.

In ArmaReforger>Prefabs>Systems>ScenarioFramework>Components find SlotMarker.et, and drag it it onto Phase0Layer:

<img alt="image" src="https://github.com/user-attachments/assets/eb63f659-5f11-43e5-bef2-b84b29b806f7" />

And rename it to SpawnMarkerSlot:

<img alt="image" src="https://github.com/user-attachments/assets/b581394d-3941-4ce0-98c1-b930f8ec306b" />

Click on SCR_ScenarioFrameworkSlotMarker:

<img alt="image" src="https://github.com/user-attachments/assets/123f8408-ca71-4ed1-877d-7e181fe6c340" />

Then in the properties scroll down to the category Map Marker and click 'set class' next to Map Marker Type:

<img alt="image" src="https://github.com/user-attachments/assets/6a754e43-517f-4ed8-a27e-8d3f8eee61f8" />

Then select SCR_ScenarioFrameworkMarkerMilitary:

<img alt="image" src="https://github.com/user-attachments/assets/58f19f56-939a-4edc-aab1-f6aa6ef281f7" />

You can add text, I've put 'Spawn Point' and change the NATO symbol using the drop downs:

<img alt="image" src="https://github.com/user-attachments/assets/5c809df3-aecb-47a0-8b4d-9313842f4b7a" />

Now when you play the mission and check the map - there will be a NATO map marker at the spawn point:

<img alt="image" src="https://github.com/user-attachments/assets/0d03fd4f-33a1-44a8-be65-23397bd0636c" />

## Add a Vehicle

Who wants to walk into the battlefield? Not I! We invented the combustion engine and by jove we'll use it. So let's make ourselves a vehicle to spawn in.

Drag another Slot.Et under Phase0Layer:

<img alt="image" src="https://github.com/user-attachments/assets/309f49c6-d473-4ccd-8a3b-92f817d4a7cc" />

And rename it 'HumveeSlot':

<img alt="image" src="https://github.com/user-attachments/assets/03619904-4d69-4095-abf7-7559f75c7067" />

Click on SCR_ScenarioFrameworkSlotBase again:

<img alt="image" src="https://github.com/user-attachments/assets/1ac135c2-a75b-4067-88a7-45e41adae086" />

Click on the '..' next to Object to Spawn in the Asset category:

<img alt="image" src="https://github.com/user-attachments/assets/615d29a2-d874-4fb6-a50f-523456ef5f1c" />

Navigate to ArmaReforger>Prefabs>Vehicles>Wheeled?M998 and select M1025_armed_M2HB.et to spawn a humvee with an M2 machinegun, and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/b0740d64-d3e1-463b-a95d-dab03ff80625" />

You can then use the cross symbol over the ground icon (the Ground Manipulation Tool) to drag the slot around whilst keeping it snapped to the floor, to change the spawn's location:

<img alt="image" src="https://github.com/user-attachments/assets/24a8d014-9d5b-4b29-997c-01042cc50c96" />

And the Rotate Tool to spin it around:

<img alt="image" src="https://github.com/user-attachments/assets/fe82ba67-1e8d-44ab-a061-6a1e3a4d0a7c" />


## Add Terrain Piece

We're also going to add a tent to mark the spawn point - however you can use this system to build whole bases for your players!

Add another Slot.Et to Phase0Layer:

<img alt="image" src="https://github.com/user-attachments/assets/233dd527-2fbf-4e35-b67e-40befd5c9de6" />

Call it TentSlot and click of SCR_ScenarioFrameworkSlotBase:

<img alt="image" src="https://github.com/user-attachments/assets/c7706a20-d833-4744-a705-becd10588d1e" />

Then the '..' next to Object to Spawn, navigate to ArmaReforger>Prefabs>Structures>Military>Camps>TentSmallUS_01 and select TentSmallUS_01.et:

<img alt="image" src="https://github.com/user-attachments/assets/ea38e290-ed60-4576-ba2f-14d47419a231" />

You can then use the manipulation tools to move this around as well!

## Change Spawn Menu

At the moment the spawn point just spawns us into the game with a random loadout. However, we want to choose our loadout (and maybe our spawn point if we add more than one).

To do this, click on GameModeSF in the Hierarchy:

<img alt="image" src="https://github.com/user-attachments/assets/93e5aff0-6361-49ca-8199-d5b6d0880ee6" />

Then under Object Properties find SCR_RespawnSystemComponent:

<img alt="image" src="https://github.com/user-attachments/assets/9519dce1-307e-4a9d-8c34-0e577a5616fd" />

Scroll down and find where is says 'Spawn Logic', which will be set to SCR_AutoSpawnLogic:

<img alt="image" src="https://github.com/user-attachments/assets/a35874aa-0a2b-4f51-b81b-a5e53d888390" />

Right click on Spawn Logic and click 'Change Class':

<img alt="image" src="https://github.com/user-attachments/assets/172525a5-878b-4639-86a8-349026cdf0c8" />

Then select SCR_MenuSpawnLogic:

<img alt="image" src="https://github.com/user-attachments/assets/56ce3464-27ee-469d-ac05-11bc74fd3630" />

Now when you press the play button, you will get the Reforger spawn menu and be able to pick your loadout and your spawn point.

# Adding Enemies
It's time to give you something to kill!


Set the phase 1 layer as your Active layer by right clicking and and selecting 'Set as Active':

<img alt="image" src="https://github.com/user-attachments/assets/37d99160-bf9b-4eaf-bc61-a202daa28514" />


Go to where your objective is going ot be, and click and drag Area.et into the centre of it:

<img alt="image" src="https://github.com/user-attachments/assets/aa34fa15-dd67-4fdd-a6ee-d1b4c6bd614c" />

Rename this area to be called Phase1Area:

<img alt="image" src="https://github.com/user-attachments/assets/53764a95-de35-4d00-9c7d-5fa936f4db30" />

We're now going to create 3 layers under this area - one for an AI group defending the town, one for an AI group patrolling around the edges of the town, and one for the task telling the player to clear the town.

## AI Group with Defend Waypoint

We need some troops to defend our town against the Imperialist American dogs.

First, add a Layer.et to Phase1Area:

<img alt="image" src="https://github.com/user-attachments/assets/ee2f33f9-177f-4092-b6f7-d81266bb47ae" />

Rename the layer 'DefendGroup':

<img alt="image" src="https://github.com/user-attachments/assets/ab3b69d9-260a-4887-9e94-dd4966668345" />

Then add a SlotAI.et to this layer - **ensure it is a SlotAI.et as other slots won't work!**:

<img alt="image" src="https://github.com/user-attachments/assets/7a25109b-2927-4916-b89a-52ddf89b297c" />

And rename this as 'Group1' and click on SCR_ScenarioFrameworkSlotAI:

<img alt="image" src="https://github.com/user-attachments/assets/d140c34e-d99c-4986-b4d1-837a89d61a59" />

Then click on the '..' next to Object To Spawn:

<img alt="image" src="https://github.com/user-attachments/assets/a5ab8cad-5957-4ab4-ad66-022a10fd0c72" />

Navigate to ArmaReforger>Prefabs>Groups>OPFOR and select Group_USSR_RifleSquad.et, and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/8e60623b-d785-4c45-81e7-8a2e2df5b295" />

Now an AI squad will spawn and will already have a defend waypoint that is spawned by default.

However, we want to control the exact area for the squad to defend, so we are going to add our own defend waypoint.

First, find a SlotWaypoint.et in the Resource Browser, and drag it into the DefendGroup layer:

<img alt="image" src="https://github.com/user-attachments/assets/02b1dd5e-6644-4914-954c-557471f7ecfe" />

Rename it to be DefendWP and click on SCR_ScenarioFrameworkSlotWaypoint:

<img alt="image" src="https://github.com/user-attachments/assets/90af8afe-351b-4850-9801-d55057d0ed82" />

Scroll down in the properties to the category Waypoint, and click on 'Set class':

<img alt="image" src="https://github.com/user-attachments/assets/15fcfee5-6810-4674-a9e6-e4f31158fd86" />

This will give you a list of the various Waypoint types.

Select SCR_ScenarioFrameworkWaypointDefend:

<img alt="image" src="https://github.com/user-attachments/assets/eecf0350-e5b4-4b6a-a34a-0a2302ab1309" />

This will then show you a blue area on the map, where any AI groups assigned to the waypoint will spread out and defend.

<img alt="image" src="https://github.com/user-attachments/assets/c9fd133d-4887-4afd-b627-f29e964e75f0" />


Under the object properties, go to Completion Radius, and set it to be wide enough to cover your whole objective. For me this is 75:

<img alt="image" src="https://github.com/user-attachments/assets/5c95cfae-4731-4195-8714-226e9226f199" />

Use the ground manipulation tool to centre the waypoint on the objective, by clicking the icon then clicking and dragging the slot:

<img alt="image" src="https://github.com/user-attachments/assets/d2a8168b-3f69-4506-b131-19cdc08d5efb" />

Now we need to assign the group to the waypoint - so click on Group1 in the Hierarchy:

<img alt="image" src="https://github.com/user-attachments/assets/1c6f918a-5e53-417b-b6ea-7ebc8c284662" />

Then under object properties click on SCR_ScenarioFrameworkSlotAI:

<img alt="image" src="https://github.com/user-attachments/assets/416975b3-0bdf-41cb-ba12-b25d2a7a9cd2" />


Scroll down to the Waypoints category and click on 'set class':

<img alt="image" src="https://github.com/user-attachments/assets/40de5a84-9d0a-4063-a55b-f58f18e9c391" />

Then click the '+' next to Layer Name:

<img alt="image" src="https://github.com/user-attachments/assets/3ef9ec75-cc39-4944-92e8-b3d170a45611" />

and type in DefendWP:

<img alt="image" src="https://github.com/user-attachments/assets/9a09661e-6110-429a-9358-18d6c5d0dbbe" />

The AI group 1 will now defend the blue area of the waypoint.

<img alt="image" src="https://github.com/user-attachments/assets/6a0c2a53-50c0-44fe-8408-ecd2b95593df" />


## AI Group with Patrol Waypoints

Now we don't just want a single group of enemies defending the objective, we want to have a small sentry group that can patrol the perimeter and potentially warn the defenders of encroaching yanks.

We're going to use a different layer for this group - you could use the same one, but it's good practise to split things up otherwise it might get hard to track.

So, again drag a Layer.et under Phase1Area:

<img alt="image" src="https://github.com/user-attachments/assets/f6103cc3-6383-4b87-910f-7053e5131482" />

Rename this layer to be 'PatrolGroup':

<img alt="image" src="https://github.com/user-attachments/assets/7734538f-f593-460c-9b9f-e2e81a8066f7" />

Then add a SlotAI.et to the PatrolGroup layer:

<img alt="image" src="https://github.com/user-attachments/assets/b7159987-bb67-4281-9803-b79011b5fdfd" />

Rename this to be Group2, and click on SCR_ScenarioFrameworkSlotAI:

<img alt="image" src="https://github.com/user-attachments/assets/f712b403-6751-4da1-b4b4-a5646770657a" />

Click the '..' next to Object To Spawn:

<img alt="image" src="https://github.com/user-attachments/assets/80762c8f-f774-4545-bf1e-5e9bf489d117" />


Then nagivate again to ArmaReforger>Prefabs>Groups>OPFOR but this time select Group_USSR_SentryTeam.et, and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/ecc36590-9cc7-4df9-b7c8-986ffb1c0bd4" />

Now for this patrolling group, we want to change its formation. The AI will default to a wedge, but this looks a bit weird when they're patrolling. Scroll down to the Common category and click the drop down next to AI Group Formation:

<img alt="image" src="https://github.com/user-attachments/assets/c8e7658b-a010-480f-a0b7-1e977477e3ad" />

Select the traditional column from the menu:

<img  alt="image" src="https://github.com/user-attachments/assets/82dd6c15-f64f-4012-9ef8-cfd5083c87b6" />

You can use the ground manipulation tool to change where this AI group spawns:

<img alt="image" src="https://github.com/user-attachments/assets/19f66228-efab-47a0-bfdd-cc695c0c487e" />

Now we need to add some waypoints! I just want mine to patrol in a box,so I'm going to add four patrol waypoints and a cycle waypoint.

To add a waypoint, drag a SlotWaypoint.et into the Patrol Group layer:

<img alt="image" src="https://github.com/user-attachments/assets/1f210ecc-1398-4c10-8fc2-9dd800d1eb87" />

Rename it patrolwp1 and click on SCR_ScenarioFrameworkSlotWaypoint:

<img alt="image" src="https://github.com/user-attachments/assets/2388302a-f846-445b-8fd1-ef557d64a51b" />

Scroll down to the Waypoint category, and click 'set class':

<img alt="image" src="https://github.com/user-attachments/assets/f898bfdb-fdac-4cb1-9729-e88a62b2aa49" />

Choose SCR_ScenarioFrameworkWaypointPatrol from the list:

<img alt="image" src="https://github.com/user-attachments/assets/27982f78-fe72-4454-87f9-a5b35c1a4be1" />

You can then use the ground manipulation tool to move the waypoint to whereever you want it:

<img alt="image" src="https://github.com/user-attachments/assets/e24c817b-c2b9-4005-96c9-e1b1bb0fccca" />


Make sure the waypoint isn't in a tree!

Repeat this process to make patrolwp2, patrolwp3, and patrolwp4 waypoints:

<img alt="image" src="https://github.com/user-attachments/assets/c1a9b5c3-e980-4e38-978f-b3b509a3d4b7" />

Create a fifth waypoint, call it patrolCycle and set its class to be SCR_ScenarioFrameworkWaypointCycle:

<img alt="image" src="https://github.com/user-attachments/assets/d324204f-1b2d-4973-85ee-cc1e8e79c85e" />

Click the '+' icon next to Layers With Waypoints to Cycle:

<img alt="image" src="https://github.com/user-attachments/assets/907949c5-6e02-4cec-8450-349823ad9ebc" />

Type patrolwp1 into the field that appears:

<img alt="image" src="https://github.com/user-attachments/assets/8d84f41e-b8ef-4a3a-8094-3728adf10e11" />

Repeat this for the other three waypoints:

<img alt="image" src="https://github.com/user-attachments/assets/b972669c-bd4e-430e-94f6-177e62e2b2ea" />

Now go back to Group2, and in the Waypoints category where is says 'Waypoint Set' click 'set class':

<img alt="image" src="https://github.com/user-attachments/assets/52d3a859-12ba-4d52-9192-20e8bea7288e" />

Click the '+' next to Layer Name:

<img alt="image" src="https://github.com/user-attachments/assets/71ed09bb-dfa8-4eae-bc04-1d86558cd03b" />

Then add lines for patrolwp1, patrolwp2, patrolwp3, patrolwp4, and patrolCycle:

<img alt="image" src="https://github.com/user-attachments/assets/daaf8df1-57cb-495d-9c1f-4842e5c1251b" />


This group will now continuously patrol through the four waypoints.

Our objective is now thoroughly defended!

# Creating Tasks

Now, the last part is to add a task that is completed when the objective is clear. We can use this same task to end the missions as well.

Find LayerTaskClearArea.et in the Resource Browser, and drag it into Phase1Area:

<img alt="image" src="https://github.com/user-attachments/assets/edee0ffe-b32c-4d3c-b8f1-b4e5a8e03a6b" />


Rename it to whatever you want really, I'll be calling it ObjectiveGoldTask - as I'll be calling my objective Objective Gold, and click on SCR_ScenarioFrameworkLayerTaskClearArea:

<img alt="image" src="https://github.com/user-attachments/assets/03647203-dfd4-41c6-a7a6-ceddd5c8b4cd" />


Scroll down to the category asset and type in US where it says Faction Key:

<img alt="image" src="https://github.com/user-attachments/assets/d92cf01c-cc89-4a86-ae56-4baa28cbeb6a" />

If you're using the US faction, you don't actually need to do this, as it will default to be the US faction. However, it is good practise as any other faction will need you to put in the Faction Key.

Scroll down to where it says Task. You can give your task a Title and Description here:

<img alt="image" src="https://github.com/user-attachments/assets/798964b0-9b1b-4f87-9a57-5053ed4b684d" />

In the Resource Browser, find SlotClearArea.et, and drag this onto your task layer:

<img alt="image" src="https://github.com/user-attachments/assets/26e387f3-e116-46d8-8c6d-d55388a9d73e" />


Rename this something like Objective Gold Task Slot and click on SCR_ScenarioFrameworkSlotClearArea:

<img alt="image" src="https://github.com/user-attachments/assets/71eea6db-50fc-4d8c-ae54-a12d432bd6c1" />


When you add this slot you will see a little pink bubble appear:

<img alt="image" src="https://github.com/user-attachments/assets/6d03cdbe-bb21-4cce-bd96-a35a6d363c27" />

This is the trigger area.

On the Object Properties, scroll down to Asset and add US to the Faction Key:

<img alt="image" src="https://github.com/user-attachments/assets/3a3eee1a-af66-4cb4-9460-378733dc6fff" />


Scroll down to Plugins and change the Area Radius to cover your whole objective:

<img alt="image" src="https://github.com/user-attachments/assets/952a3818-5c98-4661-97d8-222c3ce2dcd4" />

You can use the ground manipulation tool the centre the bubble on your objective.

Then, still in the Plugins section, type in US next to where it says 'Activated By This Faction':

<img alt="image" src="https://github.com/user-attachments/assets/89a12c94-9fcf-4ddd-b0db-60bf7ac3961a" />

Now, when the pink bubble is clear of enemies and there is a player in it, the task will be completed.

## Ending the Mission

The final thing to do in this section is to actually end the mission.

To do this, firstly click back on your LayerTaskClearArea, which I called ObjectiveGoldTask:

<img alt="image" src="https://github.com/user-attachments/assets/118f4df5-d2f5-409a-91a2-9f8bd5c39ca0" />

Then click on SCR_ScenarioFrameworkLayerTaskClearArea under Object Properties:

<img alt="image" src="https://github.com/user-attachments/assets/f4ced05d-2eac-4b05-a36f-7bc79b5e1f1e" />

Scroll down to the category 'Task State Changed Actions', and click the '+' next to 'Trigger Actions On Finish':

<img alt="image" src="https://github.com/user-attachments/assets/3681989b-4291-4a6f-af2e-3dd685895bae" />

Select SCR_ScenarioFrameworkActionEndMission from the options:

<img alt="image" src="https://github.com/user-attachments/assets/dc583180-940d-4706-b5b6-893777e6ae76" />


The mission will now end once the task is complete. However, for me, it gives me an odd 'Tie' end screen - so I want to change that to be one proclaiming my victory over the AI!

Click the box that says 'Override Game Over Type' under the End Mission section:

<img alt="image" src="https://github.com/user-attachments/assets/3e086de9-a73b-4512-b05a-2386b5316f28" />

Then click on the dropdown for Overridden Game Over Type:

<img alt="image" src="https://github.com/user-attachments/assets/a8ae8c49-3e12-46fb-9d66-13a4b3901b9f" />

I've picked EDITOR_FACTION_VICTORY for my end screen:

<img alt="image" src="https://github.com/user-attachments/assets/5398929d-72ad-4354-971e-6286e72b5113" />

Now your mission is created! Click the play button and try defeating those USSR bastards!























































