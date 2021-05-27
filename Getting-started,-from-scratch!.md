So! You want to mod, but you have no experience with this github stuff, how to use an IDE, or any of that mumbo jumbo.

This guide is meant for you!

first, there's some things you'll want to download and install which will be very helpful during this entire process, as well as in the future.
* [IntelliJ IDEA](https://www.jetbrains.com/idea/) - a powerful, user-friendly, and most importantly free IDE (Integrated Development Environment). An IDE is important because it does a lot of stuff to make your life as a coder much easier. This one in particular comes built-in with Maven, a "compiler", so you don't have to download that.
* [Github Desktop](https://desktop.github.com/) - github functionality, but with a user interface. This will help you get this template from github onto your computer without the hassle of working on a command line.

Once you have both of those installed, you'll also want to sign up with github. Once you do that, you'll be able to copy this template over to your own repository.

Navigate to the main page of this repository ([here](https://github.com/squeeny/LaunchPad)) and there should be a green button above the file structure that says "use this template". Fill out the form, and give it a name appropriate to your mod in order to make it into a copy for yourself. 
![Use This Template](https://i.imgur.com/M8HbLjC.png)

Github will navigate you to the main page of your "fork" of this repository. Once it's finished, in the same spot it said "use this template", the green button says "code", and comes with a few options in a drop-down menu. You'll want the one that says "open with github desktop".
![open with github desktop](https://i.imgur.com/O3jDqf7.png)

Depending on your system, you may be asked for permission to open an external program, and you may also need to sign into github desktop with your github account. But if everything goes well, github desktop will prompt you for confirmation to "clone" your new repository. The repository URL field should already be filled out because of the link you clicked, so all you would need to do is designate what local folder to copy it into on your computer. If you're fine with the default folder it chose (usually a folder in your documents), then go ahead and hit "clone". This will copy all the folders in your github repository onto your computer at the path you specified.

Next, you'll want to open up IntelliJ. To import your project, go to File > Open... and a prompt will ask you what you want to open. For best results, you'll want to open the file in the project called "pom.xml". IntelliJ will ask if you want to open it as a file or as a project, make sure to select "Open as project". The pom will have a nice chat with IntelliJ, and a lot of the background work of setting the project up will be done for you.

![open the pom as project](https://i.imgur.com/CJu99ln.png)

Next, you'll want to change things in the project to make it yours. In your file navigation pane on the left, find the pom.xml file double-click it to make sure it's open in the file viewer screen.

![navigate to pom](https://i.imgur.com/mhciYFn.png)

You will want to change a few things.


```
    <artifactId>LaunchPad</artifactId>
    <version>0.0.1</version>
    <name>LaunchPad</name>
    <description>A testing zone, intended to prepare your mod for liftoff.</description>
```
This section has info directly related to your mod. Most of them can be changed to whatever you want, but there are some recommendations.
Most people like having the artifact ID be the same as the name. "CamelCase" is the generally accepted way of naming things, and version numbers usually like to follow "[Semantic Versioning](https://semver.org/)", basically Major.Minor.Bugfix. (just remember not to count down!)


```
        <SlayTheSpire.version>12-22-2020</SlayTheSpire.version>
        <ModTheSpire.version>3.18.2</ModTheSpire.version>
        <ModID>launchpad</ModID>

        <!--CHANGE THIS TO YOUR STEAM INSTALLATION-->
        <Steam.path>C:/Program Files (x86)/Steam/steamapps/</Steam.path>
```
This section is less important, but it's still a good idea to keep them up to date. In other Maven applications it's definitely necessary to keep the version numbers accurate, but in our environment it's mostly going to keep ModTheSpire from warning people about possible incompatibilities that usually don't exist.

For you, what you most want to change is the ModID to one fitting for your mod, and also change the Steam.path to, well, your steam path. This is important so that IntelliJ can find the prerequisite files that this project (and pretty much all mods) depend on to work. (If you haven't already, remember to subscribe to mod the spire, basemod, and stslib on the steam workshop so those files can actually be downloaded for pom.xml to find).

at any point while you're changing the pom, IntelliJ may detect those changes and tell you "maven projects need to be imported". Go ahead and click "Enable Auto-Import" to save yourself possible headaches in the future.

The rest of the pom is a lot of boilerplate gruntwork that tells Maven how to compile the project. If you don't know what you're doing, you can leave the rest of the file alone.



Next, you'll want to look back at the file navigation pane, and find src > main > resources > ModTheSpire.json. This file has all the information ModTheSpire needs to get your mod properly displayed, as well as to tie in some functions you might use later. 

![navigate to modthespire.json](https://i.imgur.com/Irgj9Z8.png)

You'll notice that most of the fields are already filled out with special ${} entries. These all actually correspond with the names of things in your pom.xml! The modid mod the spire uses to identify your mod automatically becomes what you have in the pom's \<ModID>\</ModID> tags, the name that mod the spire displays as the mod name is what's inside <project.name>, and so on. Thanks to this, all you really need to change is the author_list field. Put whatever you want, 'cause that's what ModTheSpire will list as the developer of your mod.

Finally, head on over src > main > java > LaunchPad > LaunchPad.

![navigate to main mod file](https://i.imgur.com/vSArKOD.png)

This file is your anchor point. It's often referred to as the "main mod file" of your project, and it's what interfaces with BaseMod and ModTheSpire in order to actually get your code inside of the game.

The first thing you want to do is rename it. Again in the file structure view, right click LaunchPad and choose Refactor > Rename. Select a name appropriate for your mod. "Class" files usually want to be named in CamelCase, with the first letter of each word capitalized. So you might choose GunslingerMod if you wanted to make a character that was a gunslinger.

![refactor, rename](https://i.imgur.com/MtkSSiA.png)

As part of the refactoring process, intelliJ will automatically change anything relevant inside the file as well so that things don't break. If you like, take a look at the things that have changed. You may notice that there's some lines that are highlighted by the built-in github integration showing you what's different.

The next thing you'll want to refactor is a couple folder names. When the game is launched, all the contents of everyones mods gets dumped into the same virtual folder, starting at our java and resources "root" folders. Because of this, if any of our files share a name with anyone else, one of them will be overwritten and lead to weird mod incompatibilities. This is why we have a sub-folder inside our java and resources folder, and this is why you want to rename them to something unique to your mod. folders and packages, unlike class files, usually want to be lower case to differentiate them. So you may want to rename src > main > java > "LaunchPad" to "gunslingermod" and src > main > resources "launchpadResources" to "gunslingermodresources", or whatever works best for you. Note that when you refactor folders, intelliJ sometimes provides more details in the bottom pane. You should be safe to just confirm "do refactor".

And finally, you have one more thing to change.

The base game organizes a lot of its data with a special "ID" for each of its cards, relics, and so on. Whenever the game is looking for something, an ID is sent to it and it'll know from that what you want. However, this can lead to some problems when lots of mods are installed. What happens when two different mods both have a card called "Shoot"? In order to solve this problem, we use a "prefix" of our mod ID in front of our ID strings in order to ensure our content will not clash with other mods.

Go back to the main mod file, whatever you renamed it to. There should be a line marked by a TODO that says "Change this"

```
    public static final String modID = "launchpad"; //TODO: Change this.
```

inside the quotation marks, change it to whatever you want to. This string usually wants to be all lowercase. If you look a few lines below this line you changed, you can see how it's being used. You can call YourMod.makeID("yourcardsname") and it'll return "yourmodid:yourcardsname".

If you're curious about what the rest of your main mod file is doing here, it's interfacing with ModTheSpire and BaseMod.

BaseMod.subscribe(this) tells basemod that you want to make use of any "subscribers" you're implementing, the method named "initialize()" is automatically called by ModTheSpire and is used to actually get your mod code running, and receivePostInitialize is an example of one of the [many subscribers](https://github.com/daviscook477/BaseMod/tree/master/mod/src/main/java/basemod/interfaces) you have available from BaseMod to use.

Once you've changed your modID, you've finally gotten everything done to have a bare minimum skeleton of a mod. On the right side of IntelliJ, there should be a collapsed tab that says "maven". Click it to show the different options, and expand your mod's entry (it should match what you named your mod in the pom.xml), then expand the option labelled "Lifecycle", and double-click "package" to begin the process of assembling your mod's code.

![maven button](https://i.imgur.com/niCe819.png)
![package](https://i.imgur.com/9dldyVA.png)

If everything goes well, maven will say "[INFO] BUILD SUCCESS" and it should have spit a fresh jar directly into your slay the spire mods folder, named after what you put as your <artifactId> in the pom. If it doesn't, then you may have missed a step! Go over the instructions carefully and see if there's something you forgot, or see if you can figure out what the error is. (the way we use it, maven will always have [WARNING] entries. we can ignore those).

Finally, we can test if it works. Launch slay the spire with mods and if your mod was successfully compiled, it should appear on your list of mods. Make sure it's checked, and then hit play.

Check that your mod is installed by going to the mods list from the game's main menu, and if it worked, your mod should be listed as installed along with whatever other mods you have enabled. 

![mods menu](https://i.imgur.com/RIOtAwY.png)
![your mod!](https://i.imgur.com/SEhOOdT.png)

If it all worked out, congratulations! You've passed the first hurdle: "getting it to launch". You now have your very own mod that... does nothing. But that's what other pages on this wiki are for, to get you started on making some actual content. Additionally, the [BaseMod wiki](https://github.com/daviscook477/BaseMod/wiki) has lots of resources on what kinds of features it offers, and the slay the spire [official discord](https://discord.com/invite/slaythespire)'s modding channel is always happy to answer any questions if you get stuck. Happy modding!