Pages 1, 2 and 3 give you a basic tutorial on getting from nothing to a functioning COOP mission. This page will give additional details about specific points to add in addition to the basic COOP mission.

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

# Balance AI on Player Count

If your AI slot you will see this button under the Balance category:

<img alt="image" src="https://github.com/user-attachments/assets/4694fc68-1c96-462d-85df-8efd5b1b725a" />

If you tick this then Reforger will look to see how many players are in the game and balance the group accordingly, spawning in units from the prefab group in order until there are as many units as it thinks necessary.

You can use the 'Min Units in Group' to set a minimum number of characters to spawn.

# Add a Second Destroy Objective

We've now going to add a second objective, in my case Objective Silver, where players must destroy a USSR command truck slightly further down the road.

## Add Task Destroy Layer

Under our ObjectivesArea, we want to make another task. Go to the components section in the Resource Browser (ArmaReforger>Prefabs>Systems>ScenarioFramework>Components if you haven't starred it), and drag a LayerTaskDestroy.et into ObjectivesArea:

<img alt="image" src="https://github.com/user-attachments/assets/4814f866-fdcd-48fe-b3da-41415961d0be" />

Then call this 'ObjectiveSilver':

<img alt="image" src="https://github.com/user-attachments/assets/c1679854-6718-4bcc-be40-5e41a3697911" />

Click on SCR_ScenarioFrameworkLayerTaskDestroy:

<img alt="image" src="https://github.com/user-attachments/assets/b712ade5-b71d-4515-9aa5-244cdb2151b5" />

Scroll down to the Task category, and change the Task Title and Task Description as appropriate:

<img alt="image" src="https://github.com/user-attachments/assets/7ad95daa-5084-4793-adfe-f3e237150718" />

Use the ground manipulation tool to move it to where you want your destroy objective to be:

<img alt="image" src="https://github.com/user-attachments/assets/62fa6436-d614-4e3e-b1f3-5ccb1de838fc" />


Then find SlotDestroy.et in the resource browser, and drag this onto ObjectiveSilver:

<img alt="image" src="https://github.com/user-attachments/assets/d26db86d-f3b9-4593-b625-7c04c97503db" />

Rename this to be ObjectiveSilverTaskSlot, and click on SCR_ScenarioFrameworkSlotDestroy:

<img alt="image" src="https://github.com/user-attachments/assets/d0b68601-0ef6-4434-97bb-1f78e9875512" />

Scroll down to 'Object To Spawn.' Whatever we select here is what needs to be destroyed in order to fulfill the objective - this could be a vehicle or a destrucible piece of terrain. Click on the '..' to select the object:

<img alt="image" src="https://github.com/user-attachments/assets/46b986cc-f5c4-41e7-b449-c88eee0f1a39" />

For mine, I am picking the command variant of the Ural 4320, so navigate to ArmaReforger>Prefabs>Vehicles>Wheeled>Ural4320 and select Ural4320_command.et, then click OK:

<img alt="image" src="https://github.com/user-attachments/assets/4fe0c57c-3c67-498c-a274-2aac90fa4c71" />

Now you will have a second task, to destroy the truck. Once the command truck has been destroyed, the task will be completed.

## Add an AI Group defending it

Using the same process as before, add an AI group with a defend waypoint at the truck - but instead of creating a new layer, simply add the AI and the waypoint slots to the LayerTaskDestroy:

<img alt="image" src="https://github.com/user-attachments/assets/7dcf748f-1d51-435a-a139-415abcca719f" />

## Make Second Objective Spawn After First Objective Complete

At the moment both objectives will spawn at the same time. However, we want them to spawn one after the other. The first thing we need to do is stop the ObjectiveSilver layer from spawning straight away.

Click on ObjectiveSilver in the Hierarchy:

<img alt="image" src="https://github.com/user-attachments/assets/5145e3fb-58b8-4872-9d35-7095c93b8a52" />

Then click on SCR_ScenarioFrameworkLayerTaskDestroy in the properties on the right:

<img alt="image" src="https://github.com/user-attachments/assets/1f99df92-0a23-45aa-b8a3-4828bc3c5f7d" />

Scroll down to where it says 'Actiation' and click the drop down next to 'Activation Type':

<img alt="image" src="https://github.com/user-attachments/assets/2beb1f90-9ec8-4b57-bc4b-55f1d55e05ca" />

Select ON_TRIGGER_ACTIVATION from the dropdown:

<img alt="image" src="https://github.com/user-attachments/assets/40453673-f396-4df6-9b5f-c19754a2d027" />

Now this objective won't spawn until it is triggered.

To trigger it, we need to go back to our ObjectiveGoldTask:

<img alt="image" src="https://github.com/user-attachments/assets/47075143-7db2-46d0-b180-13b7f6278a5b" />

Click on SCR_ScenarioFrameworkLayerTaskClearArea:

<img alt="image" src="https://github.com/user-attachments/assets/bc45dcd2-d91c-47bc-b8b8-55b8164d80cd" />

Scroll down to the Task State Changed Actions - where we are currently ending the mission. Click on End Mission, and then click the '-'- icon to remove it:

<img alt="image" src="https://github.com/user-attachments/assets/93e41f84-64aa-488d-99f7-81472bb37ec0" />

Now click the '+' icon add a new action:

<img alt="image" src="https://github.com/user-attachments/assets/c320eee0-cb49-4bc8-9e32-e993979c405f" />

Select SCR_ScenarioFrameworkActionSpawnObjects from the menu:

<img alt="image" src="https://github.com/user-attachments/assets/91991a30-7226-4282-9ff1-27abc77e2821" />

Open the Spawn Objects menu and click the '+' icon next to Name Of Objects To Spawn On Action:

<img alt="image" src="https://github.com/user-attachments/assets/18a33e2d-b6e7-43a9-8d6b-d8fa8faede3e" />

Then type in ObjectiveSilver:

<img alt="image" src="https://github.com/user-attachments/assets/f89d84cd-b237-4bd0-8d0e-d423a00a32af" />

Now, once Objective Gold is completed, Objective Silver will spawn.

You can now add the End Mission action to the Objective Silver task layer, the same as in Part 2.


## Add a New Spawn point

When we've completed Objective Gold, we don't want to be running back all the way from our original spawn point! That's crazy!

So, we can add another spawn point by simply adding another slot.et to ObjectiveSilver:

<img alt="image" src="https://github.com/user-attachments/assets/2d7e72b0-4d90-45ca-a53f-ffb4554646dc" />

Which we can then call 'Spawn2Slot', and use the ground maniuplation tool to move it back to Objective Gold.

Then, the same as the first waypoint, we can add the object to spawn to be to Spawn_US.et. Now when Objective Silver spawns, it will also spawn a new spawn point at Objective Gold.








