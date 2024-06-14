# Finalising the scenario
We're almost there! There's a few more bits we need to do before we can call this a mission, however.

## MP Managers
The first is to add the additional managers - remember, we're starting from a completely blank slate! Make a new layer called "Managers", and make it your active layer.

The first manager we'll add is the Camera Manager, which sets default camera settings and can be found under ArmaReforger>Prefabs>world>Game. I'm leaving them all as they are by default:

![image](https://user-images.githubusercontent.com/12444116/169602177-3687e74e-edb8-475e-893d-a982dd1a2082.png)

The next we'll add is the Scripted Chat Entity, which can be found udner ArmaReforger>Prefabs>MP. This sets up the default chat channels, so your players can start to communicate:

![image](https://user-images.githubusercontent.com/12444116/169602384-4b3d8c6d-8975-472f-8350-a831325ea4fe.png)

In the same place we'll find the MPDestructionManager, which handles destruction for multiplayer:

![image](https://user-images.githubusercontent.com/12444116/169602587-5b7fb15d-dcc9-4b93-ae8b-dd27880ed64e.png)

Now the map entity, again in the same place. As we're on Everon, lets use the Everon Map Entity:

![image](https://user-images.githubusercontent.com/12444116/169602771-1ea7f0c0-fe3c-4991-a9ba-57fd78aa57ef.png)

In the same location we have the projectile Sounds Manager, where you can edit how far away shots can be heard:

![image](https://user-images.githubusercontent.com/12444116/169602973-54201a2a-9357-48af-bc77-58c917c0052c.png)

In the same location again there is the Time and Weather manager:

![image](https://user-images.githubusercontent.com/12444116/169603198-2a59bffe-b82f-4b52-9589-e6e6b48f7bfd.png)

This manager has a lot more options, most self explanatory, such as the time, the date, how long a day cycle is, how often the weather updates etc.:

![image](https://user-images.githubusercontent.com/12444116/169603405-ebc0da2e-e5c5-4cb8-80a5-7db30dc69a8d.png)

And finally we need to add the Radio Manager, to let our players talk on their radios, which is under ArmAReforger>Prefabs>radio:

![image](https://user-images.githubusercontent.com/12444116/169603129-4583dc16-9cc6-4141-8931-f5d8f9391113.png)

## Editing the Game Mode
The Game Mode we've entered is very basic - you just jump straight into the mission without any chance to pick your loadout. When you respawn, you respawn automatically. This means that we're going to have to edit our game mode.

### Creating a New PreFab
Before we edit it, we want to make a duplicate copy in our own folders. Open up your System layer, set it as active and right click on the GameMode_Plain1 that we added earlier, selecting "Locate Prefab":

![image](https://user-images.githubusercontent.com/12444116/169605711-329cdc42-b0a4-43df-846a-eb9001da659a.png)

This will take the Resource Browser to the file. We want to duplciate this into our own project folder, so right click on the file in the resource browser (not in the hierarchy), and select "Duplicate to 'MyProject'":

![image](https://user-images.githubusercontent.com/12444116/169605866-880857ac-7543-45e4-8846-4e9d35eed520.png)

Give it a name, I called mine GameMode_Herb_COOP. Now your Resource Browser will show new folders going down to the new GameMode:

![image](https://user-images.githubusercontent.com/12444116/169606039-7653861a-f673-45bc-b18d-715ded2608cf.png)

Make sure your world is saved, then right click on the GameMode in the Resource Browser and select "Edit Prefab(s)":

![image](https://user-images.githubusercontent.com/12444116/169606108-ba25e4b2-8da4-4e13-bbfa-ac5764a98a05.png)

This will open it up in the world editor, and should look like this:

![image](https://user-images.githubusercontent.com/12444116/169606177-0a4b7c74-939f-4a17-8a99-33dbd8577c87.png)

### Adding components to PreFab
We want to add a few new components. The first two are SCR_RespawnTimerComponent and SCR_RespawnBriefingComponent. These will add a respawn timer and will allow us to add a briefing a bit later.

To add a new component, click on "+ Add Component" at the bottom right side of the screen:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/36957f49-1cee-4737-81ef-76986bb595d2)

Then search for SCR_RespawnTimerComponent:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/37140864-23a2-4ec1-bf3d-e6e26a7db8ac)

And then click on SCR_RespawnTimerComponent, which will add a respawn timer with a default respawn of 10 seconds. This can be changed by adjusting the Respawn Time variable:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/1755c0e0-8df6-4ce4-901d-b0f396c81f3a)


Do the same for SCR_RespawnBriefingComponent, however we will be changing this soon!

And click "Save":

![image](https://user-images.githubusercontent.com/12444116/169607007-aef85627-e63e-4706-bd93-38474700d69b.png)

### Adding the new Game Mode
Reopen your mission world by clicking on the open icon:

![image](https://user-images.githubusercontent.com/12444116/169607084-1ec7e715-34d5-4250-b582-c6204f0046a8.png)

When it's open, we need to remove the current GameMode by right clicking it and selecting "Delete":

![image](https://user-images.githubusercontent.com/12444116/169607228-615546ab-258b-4034-bc6a-e854fabd6169.png)

Then find your new GameMode in the Resource Browser, under ProjectName>Prefabs>MP>Modes>Plain:

![image](https://user-images.githubusercontent.com/12444116/169607344-4adb72f2-7a98-413c-8266-0372df655b0f.png)

I want my mission to be a PvE mission with only the US available, so I'm going back to the Faction Manager under the System layer and and unChecking the "Is Playable" option for the USSR:

![image](https://user-images.githubusercontent.com/12444116/169608978-75ee0194-006a-4ea7-8720-1e3fe46d3be2.png)

### Setting Up the Respawn Menu
At the moment, our players just spawn in at the spawn point and get a random loadout. If they die, they'll just spawn there again. We want to add a respawn menu!

Edit your GameMode prefab again by finding it in the Resource Browser, right clicking and selecting 'Edit Prefab' (Make sure you've saved your world first).

Under Object Properties find SCR_RespawnSystemComponent:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/728b8247-f1f7-45e1-b8a5-accfd01e89cb)

Then, next to Spawn Logic click on the return arrow to reset the logic:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/86ce94fe-627b-483f-a9f6-cf4ebdb087a2)

You should now have a menu that looks like this:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/8ba20f04-06f4-4104-92b4-01711ee27bb5)

Click on 'Set Class':

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/793d9bf9-c1af-4d50-bf36-45a057028a9b)

And select SCR_MenuSpawnLogic:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/fe3e96c1-d73f-4505-8426-90095db44847)

You will now have the default Spawn Menu to select faction, loadout etc.

## Creating a Briefing
A scenario wouldn't be complete without a briefing!

In Arma Reforger, the briefings are known as 'Journals.' Find the default journal by going to ArmaReforger>Configs>Journal and selecting JournalDefault.conf:

### Create a Custom Journal
![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/4fac4bb7-602a-4c81-9c4a-6d5a7bfc7f52)

Right click on this and select Dupicate to my addon:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/ebc3a496-050d-422e-8192-4913400513c8)

Call it something like JournalMission, and it will appear in the resource browser:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/c84fd797-9406-45b2-9749-943c09960dcf)

Double click on this icon to open the default journal. There will be three SCR_JournalEntry - each one can be for a different faction.

Open up the first SCR_JournalConfig, and type US into Faction Key to make this the briefing for the US Faction:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/132f8e25-8341-4151-b845-22d952f73c9c)

At the moment there are only three entries, Situation, Mission and Execution. Next to Journal Entry Type you have several default headings or you can select a custom heading:
* Situation
* Mission
* Execution
* Signal
* Intel
* Custom

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/17a4c296-1066-4a23-90db-accfbdc78a29)

If you select Custom, then the paragraph heading will be whatever is written under Custom Entry Name:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/19bdbbce-710f-473e-8349-b9301a94e4a9)

Then the paragraph can go into Entry Text:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/e689ad09-2bf9-4bb1-8e5c-0d0ddd7fcc8f)

You can give your entries ID numbers, which will determine which is shown on start by the Journal Entry To Show On Start. Click on Workbench>Save to save the journal.

### Add Journal to Mission
Go back to the World Editor, and if you need to open your mission world:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/0410ae2e-2844-4a90-a8fa-b8bc7111bcfc)

Click on your game mode, then find SCR_RespawnBriefingComponent in the Object Properties:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/0af1047a-edb4-4280-8619-37e0ae07f087)

Click on the two dots next to Journal Config Path:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/d6257144-71d8-4fdb-ab06-c8c8bb3c8dbf)

Go through your mission folders to Configs>Journal and select your Journal config:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/8a2b3359-cd1f-49bb-a7c6-c818ddf2ee8e)

Then click OK. Now when you preview, when you reach the map screen you will have a briefing in the top left corner:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/fd29bf56-8ec1-418c-95a4-2afe74f6b143)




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

For the Icon, Loading Screen and Preview Image the defaults are not functional. So, you need to make your own image! Make a JPG that is 576x324 pixels, and save it anywhere (**I'm not sure if that pixel size is required**). Then go to your project folder and click "Import":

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

Then click "Publish", and your mission will upload to the workshop! If you uploaded as "Test" you will have to select the "Test Mods" selection in the filters in the workshop in order to view the mission:

![image](https://user-images.githubusercontent.com/12444116/169403654-ea6b8690-76c4-48ea-a5ac-6adb35e59e12.png)