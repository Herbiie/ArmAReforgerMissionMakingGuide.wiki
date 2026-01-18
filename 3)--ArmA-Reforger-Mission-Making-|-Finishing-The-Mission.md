So, our mission functions - we're almost there! There's just a few bits to really polish it off before we can publish the mission.

# Mission Briefing
Every good mission needs a briefing!

In Arma Reforger, the briefings are known as 'Journals.' 

## Create a Journal

Find the default journal by going to ArmaReforger>Configs>Journal and selecting JournalDefault.conf:

<img alt="image" src="https://github.com/user-attachments/assets/07d7a9d8-f28d-46a8-9540-d8c8c8e8aa7c" />

Right click on this and select Dupicate to my addon:

<img alt="image" src="https://github.com/user-attachments/assets/51942ecc-46c4-473c-810e-02878f44adae" />

Call it something like JournalMission, and it will appear in the resource browser:

<img alt="image" src="https://github.com/user-attachments/assets/51a30b7d-8063-4b7e-abce-7e8084074497" />

Double click on this icon to open the default journal. There will be three SCR_JournalEntry - each one can be for a different faction.

Open up the first SCR_JournalConfig, and type US into Faction Key to make this the briefing for the US Faction:

<img alt="image" src="https://github.com/user-attachments/assets/1dcb4778-d408-47b1-a1e2-29bdb355f09d" />

At the moment there are only three entries, Situation, Mission and Execution. Next to Journal Entry Type you have several default headings or you can select a custom heading:
* Situation
* Mission
* Execution
* Signal
* Intel
* Custom

<img alt="image" src="https://github.com/user-attachments/assets/8352c337-2266-4c5d-b94e-f0dc63c6c4ec" />

If you select Custom, then the paragraph heading will be whatever is written under Custom Entry Name:

<img alt="image" src="https://github.com/user-attachments/assets/195b74b4-4f91-4e3b-8817-01c4004000aa" />

Then the paragraph can go into Entry Text:

<img alt="image" src="https://github.com/user-attachments/assets/6cb3f68f-e4ed-416f-81b3-43da9d4884d6" />

You can give your entries ID numbers, which will determine which is shown on start by the Journal Entry To Show On Start. Click on File>Save to save the journal.

<img alt="image" src="https://github.com/user-attachments/assets/62907573-8a1a-45f5-9da5-7d3021a4bf31" />

## Add Journal to Mission

Go back to the World Editor, and if you need to open your mission world. Click on GameModeSF:

<img alt="image" src="https://github.com/user-attachments/assets/4eb72b8b-542a-4b9b-9e46-50f8947a49e6" />

The default Scenario Framework does not include a briefing, so we're going to have to add a new component to the GameModeSF entity. To do this, click on '+ Add Component' in the bottom right hand of the screen:

<img alt="image" src="https://github.com/user-attachments/assets/937fc070-fc25-4363-a0f2-0d429d38645c" />

Search for SCR_RespawnBriefingComponent, and click it:

<img alt="image" src="https://github.com/user-attachments/assets/7a19f86f-2d2f-46b2-abad-4cdac804072e" />

Click the '..' next to Journal Config Path:

<img alt="image" src="https://github.com/user-attachments/assets/a06a65d5-69f4-48cf-adfb-4c0460eb41ac" />

Select the JournalMission.conf you created and click OK:

<img alt="image" src="https://github.com/user-attachments/assets/6c3989c5-6d99-4b77-aac5-847ed90fa0a3" />

You can also tick 'Show Journal on Start', otherwise players will have to find your briefing via the map:

<img alt="image" src="https://github.com/user-attachments/assets/8e9d3c30-4444-4d0e-8fd8-dc0d5baacfab" />


# Publishing the Mission

We're now ready to get our mission uploaded to the workshop!

## Mission Header

Remember several hours ago (maybe this guide is quicker to follow than make) when we did the venal Game Setup Wizard, it made a Mission Header and I said we'll come back to it? Well here we are!

You can close the World Editor now as everything we'll be doing now is just in configs and working from the workbench window.

It might still be open, but if it's not navigate to MyFirstMission>Missions and double click on MyFirstMissionWorld.Conf:

<img alt="image" src="https://github.com/user-attachments/assets/4e03a3ca-e315-409a-9ea1-fb617a51e93e" />

Fill out the Name, Author, Description and Details fields as you see fit:

<img alt="image" src="https://github.com/user-attachments/assets/9e1d0dfc-82e3-4f95-a0a0-c5bf9c523202" />

For the Icon, Loading Screen and Preview Image the defaults are not functional. So, you need to make your own image! Make a JPG that has dimensions divisble by 4 (I used Paint.Net). Then go to your project folder and click "Import":

<img alt="image" src="https://github.com/user-attachments/assets/16c5f559-b808-4e62-9b5f-9bffafbfcb4a" />

You will then get a .edds version of your image:

<img  alt="image" src="https://github.com/user-attachments/assets/b673196b-62d5-44cb-bb70-c3c018796efe" />


Then click on the '..' next to Icon:

<img alt="image" src="https://github.com/user-attachments/assets/13513161-e3b7-4d4a-8099-5d23d6165aa1" />

Then select your image:

<img alt="image" src="https://github.com/user-attachments/assets/bf95ae98-eece-417e-8431-a4adad3cc296" />

Do the same for Loading Screen and Preview Image:

<img alt="image" src="https://github.com/user-attachments/assets/9b5ac940-875e-4f42-8fd9-c57b4fdc0e0d" />

You can also adjust the maximum player count:

<img alt="image" src="https://github.com/user-attachments/assets/9151a3e4-9518-45f2-b49d-5a9d6c27f293" />

And various other settings:

<img alt="image" src="https://github.com/user-attachments/assets/71c91578-5f8f-4845-81b5-20358e4f8a6b" />


## Upload the Mission
With all the config set up - you can upload your mission to the workshop!

Click on File>Publish to Workshop:

<img alt="image" src="https://github.com/user-attachments/assets/d761b6ed-243f-40b9-a5bb-9a06db4e20bc" />


And you will get a menu, allowing you to set the visibility, Summary/Description, add contributers, categories etc.:

<img  alt="image" src="https://github.com/user-attachments/assets/3f631902-30a3-412b-a320-97feb9c9da44" />


Hit Publish, and it will go onto the workshop for everyone to see and enjoy!

This is obviously the very basics, but hopefully it's sparked some ideas. I will add more stuff to Chapter 4 about dynamic spawning and having consecutive objectives (where completing one task will spawn the next etc.)







