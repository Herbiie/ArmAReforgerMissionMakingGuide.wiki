This is a really basic 'for dummies' guide to making a mission for Arma Reforger, currently on version 1.6.0.108 of Arma Reforger Tools - so if you have a newer version things may have changed (but hopefully not!). This has been fully updated from the previous version of this guide which was severely outdated.

In this guide we will take you from loading up Reforger and wondering where the Mission Editor is all the way through to a basic PvE/Coop scenario where players have to clear a small hamlet of USSR troops. I will use the terms missions and scenario interchangeably - scenario is correct, but I've always called them missions.

Firstly I want to thank the same people as my last guide - **Zeal**, **Dave_pilot**, **Naizarak**, **Cunnah**, **SneakyAzWhat**, **Ex0**, **Useless Fodder** and **Damodredd** as without them I wouldn't have been able to start. This updated version is entirely possible due to [Blackheart_Six](https://www.youtube.com/@blackheart_six-framework), whose YouTube videos show a lot more indepth and are an excellent place to learn more about making scenarios in Arma Reforger. If you have questions the the enfusion_scenario channel in the [Arma Discord](https://discord.com/invite/arma) is an excellent place to ask.

I also have a [Youtube Channel](https://www.youtube.com/@HerbiieIsBest) where I generally post videos of missions I've made - at the moment all Arma 3, but in the future hopefully some Reforger scenarios will sneak in.

Throughout the guide, and scenario building in general, remember to keep spamming the 'save' button, especially when messing around with new things!


# Where to make missions?
Unlike Arma 3, there is no in-game mission editor for ArmA Reforger. There's the Game Master mode, which is similar to Zeus game play, but the actual scenario editing software is in the ArmA Reforger Tools. Whilst this will be much harder to learn, it also removes all of the barriers that the mission editor had in ArmA 3, so the possibilities are genuinely endless, even if the way to get there is harder.

To download the Arma Reforger tools go to your Steam library and select the tick box "Tools" in the top left drop down menu:
![image](https://user-images.githubusercontent.com/12444116/169336203-9b907a6c-46c8-4f1f-af76-f2b27d0eeae4.png)

Then find Arma Reforger Tools and click the download button:

<img alt="image" src="https://github.com/user-attachments/assets/7e5e9aae-10cc-4513-a412-6d5d87c7d18c" />

Once its downloaded, launch it and you will get the 'Enfusion Workbench Launcher.' Enfusion is the name of the engine that runs Arma Reforger (and will run Arma 4), and the workbench is the program used for modding the engine - which includes making scenarios.

Once you're on the Launcher, you will see any projects you have already started - this will be empty for you at the start. Click on 'Add Project' to start making our scenario:

<img alt="image" src="https://github.com/user-attachments/assets/d4540ff0-ce51-4d6b-a71a-4214249b4e8b" />

Then click 'Create New Project':

<img alt="image" src="https://github.com/user-attachments/assets/1c71adc5-4f5d-4e2f-9690-97b16a2540fc" />

Type in the name of your scenario - I have called mine 'My First Mission' and click create:

<img alt="image" src="https://github.com/user-attachments/assets/c7c1fe41-677f-4796-8e9d-b80d4990f1c4" />

You can have multiple scenarios in each project - so if you are making a set of missions for your community to play, you could have one project that holds all of the missions, meaning that your community only needs to download one mod to have access to all of your scenarios.

If your scenario is dependant on other mods - for example weapon and gear mods, you can add them here, however for this guide I will just be making a vanilla mission.

Once you've clicked create, it will open up the workbench and your screen should look like this:

<img  alt="image" src="https://github.com/user-attachments/assets/f22627c0-2c3b-4714-af76-4893344383e3" />

We're now ready to start making our scenario.

# Creating the World
Both islands (or maps if you're not as old school) and scenarios are now called Worlds. A scenario will be a 'SubScene' of an existing world.

To start creating your scenario, click on 'World Editor' in the quick launch menu:

<img  alt="image" src="https://github.com/user-attachments/assets/e5747a3b-79b3-47e9-81d8-c2b1a01a0296" />

This will load up an empty world:

<img alt="image" src="https://github.com/user-attachments/assets/c9b9b074-f0bd-45b9-827d-96f5d7d881f6" />

Click on the open icon, and select which world you want to use. For this guide, I am going to use the Kolgujev map, which is called Cain in the filenames. Eden is Everon, an Arland doesn't get a cool codename for some reason and is just called Arland. In the Cain folder you will find Cain.ent (ArmaReforger>Worlds>Cain>Cain.Ent), which is the World Entity for Kolgujev:

<img  alt="image" src="https://github.com/user-attachments/assets/33ff84c5-7823-416a-accd-300955c5157a" />


Click OK and it will load up the island. Once its loaded you can navigate the map by holding right click, using the mouse to pan, WASD to move the camera, Q to move up and Z to move down. The scroll wheel will change the speed that the camera moves. Have a look around and find a nice hamlet to have you mission in.

I've picked the small village of Langonnet as the location for my scenario:

<img alt="image" src="https://github.com/user-attachments/assets/8dfba0a3-ea87-4838-96f1-1c6d15e076a8" />


## Creating a SubScene
We now need to create a SubScene of the Kolgujev map to make our scenario in. Luckily, the World is now automatically locked so we can't accidentally ruin the island.

Click on the New icon in the top left:

<img alt="image" src="https://github.com/user-attachments/assets/b89c3d8d-45db-454e-aaec-d43921260549" />

And select 'Sub-scene (of current world)':

<img alt="image" src="https://github.com/user-attachments/assets/982ca2fb-faec-4e8f-8ee7-d185d4287010" />

Then click OK.

We now need somewhere to save our SubScene. When you opened the World Editor, the workbench opened a new window for the World Editor to sit in - leaving the workbench window open. Go back to it now, and open the MyFirstMission folder (or whatever you called your project):

<img alt="image" src="https://github.com/user-attachments/assets/723e5c75-5cbc-44c4-80f4-0c0eec4376fc" />

Click 'Create' at the bottom and then 'New Folder':

<img alt="image" src="https://github.com/user-attachments/assets/1922415f-398a-4d83-b759-53a433fc6a9c" />

Call your new folder 'Worlds' then click OK:

<img alt="image" src="https://github.com/user-attachments/assets/24525195-8c5f-4bbb-9bdb-6b0f7bda2450" />

Then go back to the World Editor, and click the save icon in the top left:

<img  alt="image" src="https://github.com/user-attachments/assets/eee3003e-0c62-4218-ad0e-93bfc1eee128" />

Make sure its navigated to MyFirstMission>Worlds and give your world a name - I'm calling mine 'MyFirstMissionWorld', and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/95c06604-22d3-48ef-998d-4347d044baaf" />

There you are - you have created your first world, and it hopefully took you far less than seven days.

# Setting up the Scenario
Now that we have our world we need to set up our scenario, as right now the Workbench doesn't know what we are trying to achieve - we could be making a modified map rather than a scenario for all it knows.

## Game Mode Setup
Unlike in my last guide, where we had to manually set up the game mode, we now have a Game Mode Setup plugin that enables us to quickly add all of the required managers that tell Reforger that we are making a scenario.

On the World Editor, click on Plugins>Game Mode Setup:

<img alt="image" src="https://github.com/user-attachments/assets/633706f1-442d-4b43-b13c-5fd5c099cd66" />

And you will get the Game Mode Setup wizard appear. It will already have the Scenario Framework config loaded, which is the one we will be using. There are also configs for Game Master and Conflict modes, and you can add your own custom configs to make it easier to make scenarios to your specifications.

For now, however, just click Next:

<img alt="image" src="https://github.com/user-attachments/assets/ad5c77e3-1c38-40b3-a96b-3997d8149c45" />

It will then come up with a 'World Scan' window. This basically looks at the world and sub scene you've got loaded and makes sure you're not trying to create a new game mode when there is a game mode already loaded. IF you've followed the guide, this shouldn't be an issue, so just click 'Scan world':

<img alt="image" src="https://github.com/user-attachments/assets/d8c1e607-749a-4072-8dee-70ca7b18a767" />


This will take a few moments, then will come up with a results page telling you that you are missing a bunch of entities - but have no fear, this is the desired outcome! Just click 'Next' to continue:

<img alt="image" src="https://github.com/user-attachments/assets/99446c1d-6977-41c2-999b-70e2a542bfd7" />


Then on the next screen click 'Create entities':

<img alt="image" src="https://github.com/user-attachments/assets/f963e789-bf93-48df-8302-573e152830a4" />

You will get the World Configuration Completed screen, which will have three bullet points telling you what still needs to be manually configured - SCR_AIWorld, FactionManager_USxUSSR, and LoadoutManager_USxUSSR. Just click 'Next', and we will go on to configure those three entities in a moment:

<img alt="image" src="https://github.com/user-attachments/assets/6fbdc998-837a-4a8d-a6fa-5c6282347537" />

You will then get the Mission Header window. The Mission Header is where you can put the name, description, and author of the scenario, as well as set things like the time and date, maximum player count etc.

Click the 'Create Header' button:

<img alt="image" src="https://github.com/user-attachments/assets/3cb6b2a9-df4b-41a7-9a9d-f72c14149630" />

You will get a little warning come up, just click 'Yes to All':

<img alt="image" src="https://github.com/user-attachments/assets/deef79c2-97dc-47ca-aabf-5546a072c591" />

This will take you back to the Workshop Menu, and have a new window - just click 'Next':

<img alt="image" src="https://github.com/user-attachments/assets/ae3e0fa9-e74d-45f9-b9cd-24ffc3635a03" />

The next screen tells you that the game mode has been configured. It then says 'Give it a try and hit that Play button' - this is a LIE! Do not listen to the false Game Mode Setup wizard, for it is full of tricks. As we haven't set up any spawn points, the play button won't work yet. So just click 'Close' to move away from this blatant disinformation:

<img alt="image" src="https://github.com/user-attachments/assets/21a6198a-a3d7-4041-9b24-9a7b8be62cc4" />

We will come back to the Mission Header later, for now just go back to the World Editor, where you will see a bunch of entities under the default layer:

<img alt="image" src="https://github.com/user-attachments/assets/9183dbc4-53df-437e-a298-63fbf9a74331" />

### Set Up Navigation Mesh

Now we need to manually configure the first of the three things the wizard told us would need manually configuring.

The first is the Navigation Mesh under SCR_AIWorld - this is a file, or rather three files, that tells the AI where it can move - without it the AI will try to walk through walls.

In your Hierarchy on the left, find SCR_AIWorld under the deault layer and click on it:

<img alt="image" src="https://github.com/user-attachments/assets/40285b38-ffc9-4947-a60d-c9440c59a151" />

This will open the object properties on the right, which is where we will do most of our editting. Each entity is made up of numerous components. The three components we are interested in at the moment are the three called 'NavmeshWorldComponent':

<img alt="image" src="https://github.com/user-attachments/assets/61c11195-8b1e-40b4-9036-32b0604dc351" />

When you click on different components, the available properties at the bottom of the sidebar change. The other components let you mess around with things like what ambient animals spawn, what the AI considers cover, and what behaviours the AI will use. I'd recommend leaving all of these at their default settings.

You have three NavmeshWorldComponents as there are three types (or projects) of navigation mesh - one for characters called Soldiers, one for vehicles called BTRLike, and one low resolution navmesh.

Click on the first NavmeshWorldComponent, and you will see that for the property 'Navmesh Project' it will say 'Soldiers':

<img alt="image" src="https://github.com/user-attachments/assets/769ad13f-e930-4b1b-9682-0f01e0b56fe1" />

Click on the 'set class' button next to Navmesh Files Config under Navmesh Settings:

<img alt="image" src="https://github.com/user-attachments/assets/2b028d15-7da5-4d3f-8a14-5bca75828d68" />

This will openup two new properties, Navmesh File and Navmesh File Overide. Click ont he '..' next to 'Navmesh File':

<img alt="image" src="https://github.com/user-attachments/assets/6f2b11df-affc-4101-befd-d37f0356c75b" />


There are several navmeshes to pick from for each world, and in all honesty I have absolutely no idea what the different is. I've been using the ones in the GameMaster folder as the folder is cleaner so its easier to see which one I'm picking. So, navigate to ArmaReforger>Worlds>GameMaster>NavMeshes and select GM_Cain.nmn, and click 'Ok':

<img alt="image" src="https://github.com/user-attachments/assets/897b9f8b-93aa-4efb-88fa-7e683181fff3" />

The second NavmeshWorldComponent is the one for vehicles, so should say BTRLike next to Navmesh Project:

<img alt="image" src="https://github.com/user-attachments/assets/b5beee90-1b3b-477c-ae32-1951a9bea980" />

Follow the same process, clicking on the two dots next to Navmesh File, but this time selecting 'GM_Cain_vehicles.nmn', and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/5a26093d-301a-44b2-aaf2-4dd75b5ee2fe" />

Now, the third NavmeshWorldComponent has the Navmesh Project 'LowRes':

<img alt="image" src="https://github.com/user-attachments/assets/9e2c018e-f3b8-4e90-89df-0472667179de" />

And naturally the file for this is found somewhere completely different! Click on the '..' next to Navmesh File again, but this time navigate to ArmaReforger>worlds>MP>Navmeshes - and at the bottom you will see LowResCain.nmn. Select this and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/ade5d104-b931-422d-8764-596eb7e76d74" />

That is our navmeshes all set up - now when we spawn in AI later on, they'll know how to walk around.

### Setting up the Faction Manager

The Scenario Framework Config automatically adds the USxUSSR faction manager. This adds two factions to the scenario - the US and the USSR. For this guide we will just keep this faction manager, as US and USSR are fine for our purposes. However, there is another Prefab faction manager at ArmaReforger>Prefabs>MP>Managers>Factions>FactionManager_Editor.et. This adds FIA and Civilian factions as well. So, you could delete the FactionManager_USxUSSR and replace it by dragging the other faction onto it.

However, for this guide we will just look at the USxUSSR faction manager. Click on the faction manager, which may show as shortened to ...Manager_USxUSSR on your screen:

<img alt="image" src="https://github.com/user-attachments/assets/dbd2f3e5-e36e-44c8-8b5e-3a06bed0e746" />

Then object Object Properties make sure the component SCR_FactionManager is selected:

<img alt="image" src="https://github.com/user-attachments/assets/88678daf-ac23-481a-aed0-af233f18f8b7" />

If you go down to Unsorted you will see two SCR_Factions added:

<img alt="image" src="https://github.com/user-attachments/assets/3b36b599-82b7-4e9f-8ee9-49a248192209" />

These are your US and USSR factions. There is a lot of information in them, however all we need to set up for the moment is which factions are playable. By default both are playable - but this is a PvE scenario, so we need to make the USSR side not playable.

Open the second SCR_Faction and untick the boxes 'Is Playable' and 'Show In Welcome Screen If Non-Playable':

<img alt="image" src="https://github.com/user-attachments/assets/29b556ff-54a5-4918-85cd-fd2dd24e45e4" />

If you were making a PvP scenario you could add a limit to how many players - say you wanted a [commandos](https://www.youtube.com/watch?v=4pMsn4Rus-E) style mission where one side played as an elite team and the others as the hapless airfield guards, which was always fun.

For now, however, we will stick to a PvE mission by just unticked IsPlayable.

### Setting up the Loadout Manager

The loadout manager does already have default loadouts, however you can add new loadouts here if you want. At the moment there are six default loadouts:

* Rifleman
* Automatic Rifleman
* Machinegunner
* Grenadier
* Light AT
* Sniper

However, to demonstrate I am going to add a suppressed rifleman loadout.

First click on LoadoutManager_USxUSSR in the Hierarchy:

<img alt="image" src="https://github.com/user-attachments/assets/444c17bf-11f3-4a27-ac05-185e16e8f6c7" />


Ensure SCR_LoadoutManager is selected under Object Properties on the right, and at the bottom under 'Loadout Manager' you should have 12 player loadouts - 6 US, 6 USSR:

<img alt="image" src="https://github.com/user-attachments/assets/baec8eea-3383-46da-92ec-70bd1366f4f8" />

Click on the + next to Player Loadouts:

<img alt="image" src="https://github.com/user-attachments/assets/ddf10585-9d62-4934-9dfc-d3211c5a7d85" />


Then select SCR_FactionPlayerLoadout:

<img alt="image" src="https://github.com/user-attachments/assets/f68c0611-42a9-4486-8a04-4e995acd3bf7" />

You will then have a new loadout with four settings - Loadout Name, Loadout Resource, Loadout Image and Affiliated Faction:

<img alt="image" src="https://github.com/user-attachments/assets/b2d62569-14c8-4b33-80ec-559020e109f5" />

I'm going to change the Loadout Name to be #AR-role_Suppressed, then click the '..' next to Loadout Resource:

<img alt="image" src="https://github.com/user-attachments/assets/a7d562f4-b5de-4ed8-a2c2-32d9868bb237" />

This is where we will pick our Loadout. You can find the premade loadouts under ArmaReforger>Prefabs>Characters>Factions. I am picking ArmaReforger>Prefabs>Characters>Factions>BLUFOR>US_Army>GreenBerets>Suppressed>Character_US_SF_S.et, and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/9dbb3024-e4a3-467b-98b1-b77834024e51" />

For Loadout Image you can leave this blank or find them under ArmaReforger>UI>Textures>EditorPreviews>Characters>Factions:

<img alt="image" src="https://github.com/user-attachments/assets/ad4671c7-8e62-4a94-a778-0b443ddd1978" />

Then for Affiliated Faction, type the name of the faction from the Faction Manager that the loadout is for - in my case this is US:

<img width="355" height="140" alt="image" src="https://github.com/user-attachments/assets/6aa471ca-03fe-487d-8d84-9fce9c8cd73c" />


And that is your loadouts all configured!

## Layers
The final thing to set up are the different layers that we are going to be using. Layers just help to keep things neat and tidy in the editor as far as I am aware. I tend to go for a layer for all of the system things - like the managers we have just set up, a layer for the starting position (which I called Phase0) and a layer for each 'part' of the mission, which I call phases.

In this example I will only have one phase, but say I was making a mission where players attacked a town to a destroy a radio mast, then raided a military base to destroy a truck, then extracted, I would have three phases (plus Phase0).

So, for this guide we will start of by renaming our default layer to System by rightclicking on it, and selecting 'rename':

<img alt="image" src="https://github.com/user-attachments/assets/5c14b026-d778-411c-a44a-f160dda9fe7d" />


Call the layer 'System' and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/22cfe81f-6ea2-40ff-b1a0-e22d62f28b5f" />

Then right click on your SubScene world and select 'Create Layer':

<img alt="image" src="https://github.com/user-attachments/assets/978fc8db-56e8-410e-aa4e-8ff7ba251749" />

Call this layer 'Phase0' and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/8043c934-7e6b-463b-bb30-8440c50ce095" />

Do the same again and create another layer called Objectives, so you should end up with this (I have had to rename some things for screenshots, so you won't have the blue arrows next to Objectives or Phase0):

<img alt="image" src="https://github.com/user-attachments/assets/156f8783-8d4d-4bc4-8856-971ac40556a9" />


Excellent! We are now ready to start making our scenario!

