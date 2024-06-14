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

## Setting up Mission Introduction
The Respawn Briefing Component can be used to add some introduction text to your respawn loadout. You can have hints across the top and then **either** a description or a list of victory conditions:

![image](https://user-images.githubusercontent.com/12444116/169655313-7e0e8330-b016-4eb5-ade1-74414a2983f0.png)


Click on your Game Mode, then click on SCR_RespawnBriefingComponent:

![image](https://user-images.githubusercontent.com/12444116/169653074-d86c896d-f7a8-4bc0-9856-4ab564e5b066.png)

Go down to the properties and click on "set class" next to the word Info and the grey circle thing, selecting SCR_UIInfo:

![image](https://user-images.githubusercontent.com/12444116/169653112-c20b4da1-5523-4e08-88e8-d3e2b469823e.png)

![image](https://user-images.githubusercontent.com/12444116/169653120-d8957c8b-4a1d-4de3-bb7b-bdc47c239f96.png)

Type in a name (this does not appear in the UI), I've used "UIInfo", and type in a mission description. You can use <br/> in the Description to create new lines - I recommend typing it out in notepad first and copying it in! Remember that there is limited space and you can't scroll up or down:

![image](https://user-images.githubusercontent.com/12444116/169653351-5bad8380-f6d1-4d4d-8a26-ae0af2eed42f.png)

You can select an icon, although it's optional. This needs to be a square image (.edds format) in either the base game or your mission folder. Select this by clicking on the .. icon. This icon is shown at the top of the screen on the banner, however is overwritten by hints:

![image](https://user-images.githubusercontent.com/12444116/169653693-93e590a6-6010-4d36-a88a-083177625889.png)

It will give you a preview, and you can search for .edds to find all of the images already created.

Select a Simple Briefing Background - you can use a pre-existing one or add a new image (see below regarding importing images). I've used the Conflict_HintBanner_1_UI.edds. Select this by clicking on the .. and picking the image you want from the selection. This banner is also overwritten by hints.:

![image](https://user-images.githubusercontent.com/12444116/169653213-1d4fb9b4-f93d-461c-a96f-56b53d908a5b.png)

### Game Mode Hints
Hints will appear at the top of the screen on top of a banner.

Add a hint by clicking on the + icon next to Game Mode Hints:

![image](https://user-images.githubusercontent.com/12444116/169653913-346ca2a0-479e-43aa-a15c-5034f2de11ed.png)

And select SCR_UIInfo from the list:

![image](https://user-images.githubusercontent.com/12444116/169653930-987e8867-d366-4dfa-ab43-88f1fc7514af.png)

Both the Name and Description will appear at the top of the screen, with the icon as a background image. Add the icon as above - the three Conflict_HintBanner images are the correct size (the screenshots will appear distorted).

![image](https://user-images.githubusercontent.com/12444116/169654210-3a5831e9-28f2-440e-b91f-0d46ca521c86.png)

### Win Conditions
To add new Win Conditions, click on the + next to Win Condition. These conditions have no function other than the briefing, **however they will overwrite the description shown above**:

![image](https://user-images.githubusercontent.com/12444116/169654915-651f7698-89ed-4bb9-80d7-0448a6f9f2ac.png)

The drop down will determine which icon is next to the victory condition:

![image](https://user-images.githubusercontent.com/12444116/169655097-372362e8-f9cf-4c7f-bb06-006e10e7957d.png)
![image](https://user-images.githubusercontent.com/12444116/169655155-9782fb71-0ea1-43a8-8349-d23b24e47cfb.png)

The name does not add any text to the briefing, however the description is shown next to the icon.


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