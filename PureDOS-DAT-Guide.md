## Quest for DOS Support I: So You Want To Be A DATter

Welcome! If you're reading this guide, hopefully that means you're interested in helping out with the effort to implement DOS support for RetroAchievements. A bunch of folks have been hard at work creating the PureDOS DAT file, but there's still a lot more work to be done and any additional help is greatly appreciated! 

So why do we need this DAT file? Well unfortunately, DOS games don't work like most console games that come in the form of a single ROM file. They often contain tens or even hundreds of separate files in multiple directories, configuration files that change depending on user settings, and other unique intricacies that make it challenging to ensure everyone is playing from the same starting point. Fortunately, the DOSBox Pure core has been created, which plays DOS games from files contained in a DOSZ (zip) file and stores any new/modified files during runtime in a separate location. Along with an optional DOSC file for settings, this allows DOS games to be hashed by RA just like console ROMs. More information on DOSBox Pure can be found on its [GitHub page](https://github.com/schellingb/dosbox-pure).

In order for RA to have a valid set of hashes for DOS games, each game's file structure has to be manually added to a master PureDOS DAT file. That's where you come in. Quite a few games have already been added to the DAT, but there are thousands of DOS games out there and the only way they can eventually get achievement support is if they're in the DAT. Assistance in this effort will ensure a wide range of games are available for RA developers to create sets for.

The first step in helping out is to get access to the Discord. **_(Access procedures pending potential Discord channel restructure)_** The Discord channel is used for coordination and asking questions. The latest version of the DOSBox Pure core is uploaded to a channel there and you can get a link to the Google Sheet being used to track game additions. The spreadsheet will allow you to easily check which games have already been added as well as which games are being actively worked by other users to prevent duplication of effort.

Once you've selected a new game to add to the DAT, it is recommended to look up some information online about the game and running it in DOSBox. Here are some example pages to check out:
* [MobyGames](https://www.mobygames.com) - This site contains lots of historical information about games that will be useful during this process, such as developer name, year of release on DOS, patches, and details of releases and rereleases.
* [PCGamingWiki](https://www.pcgamingwiki.com) - See if there's a page for your game here, as sometimes they will contain information about running the game on DOSBox (such as what cycles the game runs best at).
* [DOSBox Compatibility List](https://www.dosbox.com/comp_list.php) - This site identifies how well games run in the latest vanilla version of DOSBox and the comment threads will often contain useful information on compatibility.
* [VOGONS](https://www.vogons.org) - This a forum dedicated to getting old games to run on new hardware. It is recommended to search here for any threads dedicated to the game you're planning to implement.
* [The Patches Scrolls](https://www.patches-scrolls.de/home) - A website that hosts downloads of official and unofficial patches for old games. Useful resource to acquire any official bug-fixing patches for your game.

Now that you've looked up information about your game and running it in DOSBox, it's time to determine what source media you're going to use.

## Archive Sourcing

In order to make it easier for users to determine if they have compatible source media, we tie each of the DAT file entries to an archive source where possible. One of the first tasks when adding to the DAT is identifying which source to utilize. Certain sources tend to be more preferred than others. Below is a list of the generally-used sources, starting from the most preferred.

**Redump**

Redump is an effort to create an archive of game CD/DVD releases. Their website can be found at [redump.info](http://redump.info/). While CDs did not exist for a portion of DOS' lifetime, many older DOS games were later rereleased on CD. If possible, it is preferable to use these as an archive source as they tend to be the most up-to-date and widely-available versions of games. Find and note down the web address for the page of the specific disc being used. Generally, the latest (USA) version is used as a source, unless there are specific reasons not to (such as another version being more complete or compatible).

**The Good Old Days (TGOD)**

If you need to use a floppy disk as a source instead, the (current) best place to source would be The Good Old Days, a website previously dedicated to archiving game floppies. Unfortunately, they stopped their archiving efforts as of a few years back, but they managed to create a pretty large archive prior to that. Their image catalog can be found [here](https://www.goodolddays.net/en/diskimages/), but note that these pages have been deprecated and are no longer linked from their main website.

One nice thing about TGOD is that they focused on using Kryoflux hardware to dump the images for the site. As part of the dumping process, a Kryoflux can actually determine whether sectors on the floppy have been altered from their original configuration, allowing for verification of good dumps of pristine media.

At TGOD, the various images are identified by their status - VERIFIED, UNVERIFIED, RESTORED, MODIFIED, CRACKED, or BAD. When using installation images, here are things to keep in mind regarding each of the status conditions:

* VERIFIED - The best possible images to use, these have had multiple matching images submitted that Kryoflux indicates have not been altered.
* UNVERIFIED - Only a single image has been submitted to TGOD, but Kryoflux indicates it has not been altered. Acceptable to use if there are no VERIFIED entries available.
* RESTORED - These images had alterations identified by Kryoflux, but have been reconstructed to a known good state by TGOD. Acceptable to use if there are no VERIFIED entries available.
* MODIFIED - Images that Kryoflux indicates have been altered from their original state, but are still capable of running. These can be used if there are no other options available, but note that there may be issues such as user profiles/saves that get installed and need to be deleted before adding the game to the DAT.
* CRACKED - This means that a copy protection crack has already been applied to the image. These are not recommended to be used if possible, since DOSCs allow us to apply copy protection patches without altering the original files.
* BAD - It is not recommended to use these images as they have bad sectors identified and may not function correctly.

Make sure to check the entries for version number, language, and any notes that TGOD has provided. Similar to Redump, make note of the web address for the page of the image you'll be using. For pages with multiple images listed, you can alter the ID in the address to the one you're using and it will show up first on the page.

**Total DOS Collection (TDC)**

If a game is not archived on either Redump or TGOD, another possible source is the Total DOS Collection. Originally, TDC was just an archive of installed games in a ready-to-run format, but in the last few years they have been adding more installation media to their archive. When using TDC, try to use the latest version of the archive available as they release a new version each year (the current version as of the writing of this guide is #22 from August 2024). Psyraven has created a [TDC DAT Browser](https://puredos.github.io/tdc-browser/) that you can use to create links for referencing TDC entries in the PureDOS DAT files.

**Other Sources**

Between Redump, TGOD, and TDC a lot of DOS games are covered. Of course, there will always be outliers due to the nature of old games and potentially lost media. Other sources that may be used include certain users on Internet Archive doing archival work or foreign websites that have archives of non-English games. In general, if the website provides the capability to download a commercial game, the link cannot be provided in the DAT. You may reference where you sourced it from in your Pull Request on GitHub, but do not provide a link there either.

The exception to this is freeware. If a game has been released as freeware, you do not have to use any of the sources mentioned above. You can just link to the official page where it can be downloaded (or a fan page if the official site no longer exists). Note that "abandonware" is not actually a thing and a game is only considered freeware if the original publisher has designated it as such.

**Special Note: eXoDOS**

eXoDOS is another DOS game collection effort, but it is effectively a pirating project. Do not reference eXoDOS as a source for the PureDOS DAT.

After you have identified an archive source, you are ready to install your game and begin the DOSZ creation process.

## DOSZ Creation

Assuming you are able to use installation media for your game, the next step is to produce a clean install of the game files. This will allow you to collect them in a zip file to create your DOSZ. The easiest way to do this is to use a separate standalone version of DOSBox. Personally, I use [DOSBox Staging](https://www.dosbox-staging.org/) which allows for some advanced features that make the process easier (notably, it allows you to use the `imgmount` command to mount multiple floppies/CDs at once and switch between them on the fly). Specific tips in this section will use DOSBox Staging as a reference. If you use a different version of DOSBox, you may need to look up how features work in that version.

Before starting, it will be easier if your install media images are in the following formats:
* Floppies: `.img` (or `.ima` which is effectively the same thing)
* CDs: `.ISO`

Start up DOSBox Staging and run the following command:
* Floppies: `imgmount a disk1.img disk2.img disk3.img -t floppy` (where disk1.img, disk2.img, etc. are the filenames of your floppy images)
* CDs: `imgmount d CD1.ISO CD2.ISO CD3.ISO -t iso` (where CD1.ISO, CD2.ISO, etc. are the filenames of your CD images)

This will mount all of your floppies/CDs at once and activate the first one in the list. After this, you can hit Ctrl-F4 to switch to the next image in the list. This will not make any visible changes in the main DOSBox Staging window, but you can see the change in the separate terminal window that runs alongside.

Now you can switch to `A:\` or `D:\` (depending on whether you are using a floppy or CD). Find the installation program. This is typically something like `INSTALL.EXE` to the point that, nine times out of ten, you can just type `install` and it will work. If not, you will need to use `dir` to examine the file listing and find the installation program. It may be in a directory, especially in the case of CDs. You can switch to a directory using the command `cd DIRECTORY` where DIRECTORY is the name of the directory. `cd..` will bring you back up a level.

(Note that some older games may not have an installation program at all, especially if they were designed to run from the floppy disk. In those cases, go to your C: directory in DOSBox after you've mounted the disk image and run the command `copy a:\*.*`. This will copy all files from the disk to the hard drive. Then you can skip the installation steps below and start with zipping up the files into a DOSZ.)

Once you've started the installation program, I recommend having a document program open alongside to take notes. You will need to keep a record of the exact selections you make while performing the install. Whether you end up needing this later will be determined at a later point, but you can save yourself the trouble of rerunning the installation later if you write it down now. Make note of the exact choices, such as `Select Sound Card: SoundBlaster Pro`.

Here are some typical installation options and how to handle them:
* Installation directory: This generally doesn't matter too much. You can just install to the default. The programs users build DOSZs with will sort files into the proper directories. You don't need to record this one in your installation instructions.
* Sound: In general, the "default" for sound selection will be SoundBlaster Pro if it is available. If there are issues with SoundBlaster playing, AdLib may also be used. If the game supports MT-32 sound, that can be ignored for now as it will be added as an option later in the process.
* Graphics: You should always select the best graphics and highest resolutions. **_(Should we define a specific resolution to target? 640x480?)_**
* Install size: This usually only appears for CD-based games. Initially, you should select the smallest install size. This will give you the minimum number of files required to run the game with the CD mounted. When attempting to get the game to run without the CD later, you might have to come back and try the largest install size.
* Joystick: Do not enable the joystick if given the option, as DOSBox Pure automatically converts controller inputs into mouse/keyboard inputs.

After installation, do not run the game. If it auto-runs after the install program, try to quit out as quickly as possible. If your game has any official patches from the developers that fix critical bugs, you should apply those now. If the patch is an executable file, you will need to run it from within DOSBox.

After patching, zip up everything in the base install directory where the game executable is. This will be your DOSZ and we want to keep the files exactly as they are after installation (and official patches). Name the file in the following format: `GAMENAME (YEAR) (COMPANY).dosz`. GAMENAME should follow Chapter 2 of [The Official No-Intro Convention](https://datomatic.no-intro.org/stuff/The%20Official%20No-Intro%20Convention%20(20071030).pdf). YEAR and COMPANY can be found on the [MobyGames](https://www.mobygames.com) page for the game.

Next, you'll want to take a look at the files inside your DOSZ and determine which, if any, can be removed. (Note that you can just add `.zip` to the end of the filename to make it open as a normal zip file, but you'll need to remove it to run it in DOSBox Pure later.) Before performing this step, I would recommend making a backup of the full DOSZ, just in case you accidentally remove a necessary file. For files that can (generally) be safely removed, please refer to [this document](https://github.com/PureDOS/DAT/wiki/Dispensable-Files).

Lastly, you'll want to extract any configuration files (if present) to potentially move them to your DOSC. They will often have extensions like `.cfg` or `.ini`. One of the easiest ways to find them is to sort the installed files by date modified. In general, files copied from install media will retain their original timestamps, but configuration files will be new files written to the hard drive with a timestamp matching the time you installed the game. Remove the files you find and store them separately, as we'll need them in the next step. The files are usually in the base install directory, but if they're in a subdirectory make sure to keep the folder structure intact.

If the game requires the CD to run, you'll need to convert the CD image to uncompressed CHD format using the CHDMAN program and place it in a directory labeled `CD` in the DOSZ. Note that CHDMAN normally compresses the CHDs it creates, so you'll have to use the command line parameter `-c none` to prevent compression. Alternately, you can put the following line in a .bat file and run it in the same directory as the CHDMAN executable and your image files:

    for /r %%i in (*.cue, *.iso) do chdman createcd -c none -i "%%i" -o "%%~ni.chd"

If the CD image had one or more audio tracks in addition to the data track before you converted to CHD, then you will also need to use the program [CHDtoOGG](https://github.com/PureDOS/CHDtoOGG) to compress the audio tracks. Follow the usage instructions on that page and make sure to include the `-x` parameter. Generally, we use the default setting for quality. If your game only uses the audio tracks and not the data track, also include the `-n` parameter to output an empty data track. Save the XML output for later, you'll need it when you produce your DAT input. For now, place the .bin, .ogg, and .cue files output from CHDtoOGG into your DOSZ instead of the CHD.

Now it's time to create the associated DOSC file for your game.

## DOSC Creation

To make it easier for users to run the DOSZ files, we use associated DOSC files for automation. They contain things like configuration files, core option settings, commands to run the game, copy protection patches, and more. Like DOSZ files, you can add `.zip` to the end of the filename to treat it like a regular zip file.

The core of a DOSC is the `DOS.YML` file. This file contains core settings and startup commands for your game. Detailed descriptions of options can be found in [the DOS.YML readme](https://github.com/PureDOS/DAT/blob/main/yml/README.md). For now, create a new file named `DOS.YML` and open it in a text editor. There are two lines you need to add initially (more will likely need to be added later when you start testing the game).

The first line will be for the CPU speed setting. DOSBox Pure will generally automatically set a CPU speed based on the year in the DOSZ filename. However, it has become standard procedure to include a specific CPU speed setting in the `DOS.YML` even if it is the same as the game's release year. For games from 1990 or earlier, add `cpu_year: XXXX` where XXXX is the year. For games from 1991 or later, use `cpu_max_year: XXXX`.

The next line will be your run command. Add `run_path: C:\GAME.EXE` where GAME.EXE is the executable or batch file that runs the game.

Once you've got those lines added, you can zip up the `DOS.YML` into a DOSC file with a filename matching your DOSZ (`GAMENAME (YEAR) (COMPANY).dosc`). Make sure the DOSC is located in the same directory as the DOSZ.

Now put any configuration files you removed from the DOSZ into your DOSC. When running games, DOSBox Pure looks at the file structure of the DOSC first before falling back on the DOSZ. So if you have files duplicated in the DOSZ and DOSC (which might be necessary in certain cases), DOSBox Pure will use the DOSC version instead. File structure is maintained, so make sure to put files in a subdirectory in the DOSC if that's how they were arranged in the installation directory.

Next, it's time to begin testing your game in DOSBox Pure.

## Testing in RetroArch

Okay, that's enough setup. Now it's time to test your game in a runtime environment and determine any tweaks you need to make to your DOSZ or DOSC. You'll be doing this in RetroArch, which will be the primary method of playing the games once RA supports DOS. Make sure you've got the latest build of the DOSBox Pure core from the Discord channel and placed it in RetroArch's cores folder. This is very important as many changes and bug-fixes have been implemented into these builds over the last few months. As noted earlier, you also need to make sure your DOSZ and DOSC files are in the same directory.

Now you can run the game using the DOSBox Pure core from within RetroArch. Be sure to take notes while testing the game, as you will likely have to make a number of changes to your setup based on how it runs. This part of the process is more of an art than a science, so it's difficult to provide step-by-step instructions, but here's a list of some of the things you should be looking out for:
* Take note of how the game starts. What appears first? Is there a long load time prior to any company logos appearing? We will be adding a command when we update the DOSC to skip any DOS screens that appear before the game loads (WAITMODECHANGE), but sometimes that command can skip over part of the game itself, so it's important to familiarize yourself with how the game looks as it loads. If there are long load times, we can add a command to skip ahead so the user doesn't have to wait through them.
* What speed is the game running at? Is it running too fast or too slow? We set the CPU cycle speed when we created the DOSC, but there are many times when that needs to be adjusted to make the game run at the correct speed. If you're unfamiliar with how fast the game should be running, you can reference some of the sites mentioned in the introduction or look up some YouTube videos - sometimes there are videos of games running on actual DOS hardware.
* Play enough of the game to test most of the gameplay involved. Given how long many games are, playing through them in their entirety is a bit much to ask for, but you should play enough to have a good idea of how it's going to run for the users. Make sure to try any different gameplay types that are present in the game, as sometimes they can run at different speeds depending on how they were coded.
* Change some in-game configuration settings and save your game (if the game supports it). Then close the game, open it again, and reload your save. Check to see if the settings are still changed. This will let you know if everything is being properly saved to the game's `.pure.zip` file, which is where DOSBox Pure saves any files that are changed during runtime (it can be found in RetroArch's saves directory).
* Is the game playing music and sound effects properly? If not, you may have to go back to the installation step and select a different sound card - then just put the new config file generated by that install into your DOSC.
* Does the game have any copy protection? If so, we can add a patch to the DOSC in the next step to prevent users from having to deal with it.

After you've performed sufficient testing, the next step will be to update your DOSC with any changes you identified. However, there is one additional test we need to perform. Any DOSZ we produce needs to be able to run standalone without the DOSC. To test this, move the DOSC file into another directory away from the DOSZ. Also, delete the `.pure.zip` file for your game from RetroArch's saves directory if present. Now run the DOSZ by itself in RetroArch. Remember how we removed the config files from the DOSZ and put them in the DOSC earlier? That means the game won't have any config files when running the DOSZ by itself. Games will usually handle this by either giving an error or playing without any sound. If this occurs, try to run a setup program from the DOSBox Pure menu and select sound options, then run the game's executable again. If the game runs with sound correctly, then you do not need to do anything further.

However, if there is no setup program in the DOSZ, or the game does not start even after configuring the settings, then you will need to put the configuration files in both the DOSZ and the DOSC. This is why we took the time to record our selections during installation. If the configuration files are in the DOSZ, then in order for users to build the DOSZ on their own they have to match the exact installation steps. We will add the installation steps to our DAT input later on. We also duplicate the configuration files in the DOSC so that they can be sourced from there if necessary.

After performing your initial testing, we can move on to updating the DOSC based on the results.

## Updating Your DOSC

Now that you've got an idea how the game runs in DOSBox Pure, you can begin tweaking your DOSC to fix any issues.

**run_input**

The first thing you'll want to do is add a line to your DOS.YML file for `run_input`. This will specify commands to run at startup. You can find full documentation of possible inputs [here](https://github.com/PureDOS/DAT/blob/main/yml/README.md#run-input-sequence), but you'll want to start with `run_input: (WAITMODECHANGE)`. The `(WAITMODECHANGE)` command starts playback after the first video mode change. This is useful for bypassing the DOS console that often appears at startup. You'll want to go test it out in RetroArch and make sure it works correctly before moving on.

If `(WAITMODECHANGE)` does not work correctly, or if there is an extended load time prior to any company logos appearing (such as sound initializing), then you may want to use the `(WAIT)` command. Putting `(WAIT:XXXX)` (where XXXX is a number of milliseconds) in your `run_input` command skips the specified number of milliseconds, allowing you to bypass load times and make the game start instantaneously for the user.

`run_input` can also be used in situations where selections need to be made with the keyboard prior to the game starting. For instance, some games do not have a separate setup program, but instead have the user select settings at every startup. Using the keyboard key names found in the [readme](https://github.com/PureDOS/DAT/blob/main/yml/README.md#run-input-sequence), you can have your DOS.YML file automatically make selections for the user.

A combination of the above options will let you streamline the playing experience for users. This process can take some trial and error, especially with wait times, so you'll likely need to do a lot of repeated testing and then changing the DOS.YML.

**Copy Protection Patches**

Many DOS games had some sort of copy protection. This generally took the form of quiz questions that ask you to look up something in the manual or use an included code wheel. However, most of these games have had some form of copy protection bypass patch developed over the years. In general, we do not include "cracked" versions of games in the DAT (unless that is literally the only version available), but the DOSC can be used to apply these kinds of patches during runtime.

The DOSC supports binary patches in IPS, BPS, VCDIFF, or XOR formats. It is recommended to use XOR via the program found [here](https://github.com/PureDOS/MakeXORPatch). If you have a version of your game's executable that has a copy protection patch applied, you can use MakeXORPatch to compare it to the original unaltered executable and produce a `.XOR` file with the same name (example: `GAME.EXE.XOR`). Placing this file in your DOSC (matching the directory structure of the DOSZ) will cause the original file to be updated at runtime to match the version without copy protection.

Note that in rare cases, copy protections may be difficult or impossible to remove, depending on the specific implementation.

**DOSC Menu Options**

In order to provide users with the ability to set certain options (such as sound and language) without needing to run game setup programs, we can configure our DOSC to provide several menu options at startup. Detailed instructions on how to set up the launch configurations can be found on [the main DAT page](https://github.com/PureDOS/DAT?tab=readme-ov-file#dosc-launch-configurations).

You will likely need to have multiple versions of your configuration files to set up the DOSC properly. This will require either running the setup program or even the installation program again and selecting other sound or language options. You will need separate configuration files (and DOS.YML files) for each potential combination of sound/language. Note that the DOS.YML files in DOSC subdirectories inherit all entries from the DOSC's base DOS.YML unless a line is specified, in which case it overwrites the base.

The startup options are also useful for other things in certain rare cases, such as when there are separate executables in the same DOSZ that the user may need to run (like with episodic games). In these cases, make sure to include the line `run_utility: true` in each option's DOS.YML to prevent DOSBox Pure from automatically starting the selected option on subsequent boots.

We do not give names to the default option settings (typically SoundBlaster sound and English language) and just leave them in the base DOSC directory. They will then show up as "Default" on the launch menu.

**Sound Options**

Many old games supported the Roland MT-32 family of sound modules. These synthesizers were external devices that produced significantly improved music in games that were designed to support it. You can find a good list of games that support MT-32 on [the VOGONS wiki](https://www.vogonswiki.com/index.php/List_of_MT-32-compatible_computer_games). Take a look at that list and see if your game appears there. If it does, we'll now add an option for the user to select MT-32 sound at startup.

Why do we make this an option instead of the default? In order to enable proper MT-32 sound support in DOSBox, users will require a separate sound driver ROM that not everyone may have. Appropriate sound driver ROMs can be verified with the [PureDOSDAT_Extra.xml](https://github.com/PureDOS/DAT/blob/main/PureDOSDAT_Extra.xml) DAT file.

After confirming that your game properly supports MT-32 sound, you need to determine which sound driver to use. If 'yes' appears in either the "CM Series" or "MT-32 'New'" columns on the VOGONS wiki, use the `CM-32L ROM v1.02 (1989) (Roland).dosx` driver. If 'yes' appears in the "MT-32 'Old'" column instead, use the 'MT-32 ROM v1.07 (1987) (Roland).dosx' driver. If 'Roland SC-55' appears in the "Original Audio Hardware (if not Roland MT-32)" column, you can add the `SoundFont Roland SC-55 Presets (2015) (Deemster).dosx` (General MIDI) driver as an option in addition to the MT-32 driver.

Once you've identified which driver(s) your game utilizes, you can set up the options in your DOSC. For MT-32 options, ensure the DOS.YMLs have the line `sound_mt32: CM-32L ROM v1.02 (1989) (Roland).dosx` or `sound_mt32: MT-32 ROM v1.07 (1987) (Roland).dosx`. For General MIDI (Roland SC-55) options, include the line `sound_midi: SoundFont Roland SC-55 Presets (2015) (Deemster).dosx`.

Some very old games may support Tandy (3-voice) sound. This often provides slightly better sound quality than the default PC speaker. In these cases, we will make Tandy sound the default and PC speaker the option since no additional files are required.

**Language Options**

Similar to the sound options, if the installation or setup programs allow for selection of languages, we add them here. As before, you will need to include separate configuration files for each option. Some games may use command line parameters to select language instead, in which case you will just need a separate DOS.YML file with an updated `run_input` line.

**Converting CD games to run without the CD**

In certain cases, some games that normally require the CD to be mounted in order to run can be setup to run without the CD. This allows us to remove the CD image from the DOSZ, significantly reducing the total file size. Unfortunately, the method of doing this can vary greatly from game to game. Here are some suggestions to get you started:

* The easiest thing to do is a Google search. Somebody else may have already done the work for you and provided instructions on how to set it up.
* If the installation program allowed you to choose the install size, go back and reinstall using the largest option. Create a new DOSZ with this larger install and without the CD image. Try to run it. Sometimes, the largest install size is enough to allow the game to run without the CD.
* If it still won't run, take note of any error messages the game displays. They might identify what files it is looking for on the CD. If so, try copying those files from the CD to the game install directory, maintaining folder structure. Also check in any config or ini files to see if there's a line that identifies the CD drive. You'll need to update those to point at the C: drive instead.

If any of the above works and you manage to get the game running without the CD mounted, be sure to note down the steps you took as you'll need to include those in your documentation later. You can then remove the CD image from the DOSZ.

## Adding Variants

Variants allow you to add certain alternate versions of a game to a separate DAT file from the main one. We typically only use this in a few specific cases, listed below.

**Installation Variants**

Installation variants should only be added in cases where hashes for the install media cannot be linked (via Redump, TGOD, or TDC). If you had to procure the game from elsewhere, an installation variant will provide hashes to allow users to confirm that their install media matches.

If this is applicable to your game, put the install media images in a separate DOSZ file and add `(Installation)` to the end of the name.

**Digital Store Variants**

Many DOS games are currently available for purchase on digital storefronts like Good Old Games (GOG) or Steam. If you have access to your game from those storefronts, you should check and see if you can build your DOSZ from those copies. If you can, then you do not need to add a variant and can just note in your documentation that the digital versions match the base.

If the digital store versions do not match your base DOSZ in a significant way, then you can create a new DOSZ for the digital version. Add `(GOG)`, `(Steam)`, or `(GOG, Steam)` to the end of the name as applicable. However, before adding a variant for this, you should also check and see if you can change the way you installed the game or how you set up config files to get your base DOSZ to match the digital versions. It is better to have fewer different versions as that will keep the total DAT size down.

You will also need to create a separate DOSC with the same name as the variant, even if the contents of the DOSC are the same as the base.

**Unofficial Patch Variants**

In very rare cases, you may want to add a variant for an unofficial patch that was created to fix one or more critical bugs with the game. In general, we don't tend to add unofficial patches that attempt to modernize older games by improving the graphics or updating the control scheme.

If you have an unofficial patch you'd like to add, create a new DOSZ with it applied and add the name of the patch in parenthesis at the end of the filename.

You will also need to create a separate DOSC with the same name as the variant, even if the contents of the DOSC are the same as the base.

## Updating the DAT

At this point, you should have your DOSZ and DOSC files for the base game and any variants you'll be including, and they should be tested and running correctly within RetroArch. It's now time to create the necessary documentation and update the DAT files on GitHub.

The first thing you'll need to do is to use [MakePureDOSDAT](https://github.com/PureDOS/MakePureDOSDAT) on your DOSZ files. Put the MakePureDOSDAT executable in the same folder as your DOSZ files and use the command prompt to run the following command: `MakePureDOSDAT PathToFile.dosz PathToAnotherFile.dosz >MyPureDOSDAT.xml`. This will create an XML file containing the data that you will be adding to the DAT files.

Next, you'll need to add some additional information to the MakePureDOSDAT output. Open up the XML file you produced in the last step in a document editor (such as [Notepad++](https://notepad-plus-plus.org/)). You'll see an entry for each of your DOSZ files that starts with `<game name="file.dosz">` and ends with `</game>`. For the base game entry, after the `<developer>Name</developer>` line, you will add the following additional lines:

* Put source media information and installation instructions, to include any steps for enabling the game to run without the CD as well as steps for applying official patches, between `<comment>` and `</comment>`.
* Put a brief list of the contents of your DOSC/DOS.YML between `<comment_dosc>` and `</comment_dosc>`.
* Put a link to your installation media source (Redump, TGOD, or TDC if applicable) between `<link type="media">` and `</link>`. NOTE: Do not put any links to download sites, unless the game is freeware (in which case you should use `<link type="freeware">` instead).
* Put a link to an official patch you've applied (if applicable) between `<link type="patch">` and `</link>`.

You can use multiple lines and indentation in your comments to make it easier to read. Here is an example of what the additional lines will look like:

    <game name="Torin's Passage (1995) (Sierra On-Line).dosz">
            <description>Torin's Passage</description>`
            <year>1995</year>
            <developer>Sierra On-Line</developer>
            <comment>
                    Installed from Redump-verified CD-ROM: Torin's Passage (USA)
                    During install, make sure to select NO for performing automatic hardware and graphics speed tests
                    Installation options:
                            Audio: Sound Blaster
                            Directory: C:\SIERRA\TORINDOS
                    After install, copy the FRENCH, GERMAN, MOVIE, and PATCHES directories from the CD to the install directory
                    Then copy the files RESMAP.000, RESMDT.000, RESOURCE.AUD, RESOURCE.SFX, and RESSCI.000 from the CD to the install directory
                    Make the following changes to RESOURCE.CFG (no spaces at the end of these lines):
                            Change line 22 to resSfx= C:\
                            Change line 23 to resAud= C:\
                            Change line 24 to resMap= C:\
                            Change line 25 to movieDir= C:\MOVIE
                            Change line 26 to patchDir= C:\;C:\PATCHES
                    Copy the files from the official Torin's Passage patch to the PATCHES directory in the install directory
            </comment>
            <comment_dosc>
                    CPU max year set to 1995
                    Auto start
                    Configuration files
                    English, French, and German language options
                    Customized .BAT files to start the game in each language
            </comment_dosc>
            <link type="media">http://redump.org/disc/10234/</link>
            <link type="patch">http://www.sierrahelp.com/Patches-Updates/Patches-Updates-Games/MiscGamesUpdates.html#Torin</link>
            <rom name="BOOTDISK.EXE" size="36371" crc="031d1607" md5="baedf560bf41f48859d5f015886aeb8d" sha1="eb798411b03ef4be39217d5539edad1e5be31607" date="1995-11-06 18:27:50"/>

For installation variants, you can just add a `<comment>` describing the source media and `<link type="media">` to link to the archive page. For digital variants, just use `<comment_dosc>` and `<link type="store">` with a link to the store page for the game. For unofficial patch variants, use `<comment>` to describe the patch and `<link type="patch">` to provide a link to the patch download.

If you used CHDtoOGG in an earlier step to compress CD music tracks, you will also need to replace the `rom` entries for the .bin, .ogg, and .cue files in your XML with the output you recorded from CHDtoOGG. Remember to keep the files in a `CD` directory (i.e., `name="CD/Game Name (Track 1).bin"`).

Now you're ready to submit a Pull Request on GitHub. As part of the PR, upload all DOSC files for your game to the DOSC directory and update the appropriate DAT XML files with the output from MakePureDOSDAT. Make sure to insert your game's data in the appropriate alphabetical spot in the DAT file.

For the PR description, you'll want to include (at a minimum) source information, installation instructions, and DOSC contents. Here is the template I use for my own PRs:

    ## Game (Year) (Developer)
    
    ### Source Media
    
    - Installed from Redump-verified CD-ROM: [XXXX](http://redump.info/disc/XXXX/)
    
    - Installed from X X.X" floppy disks matching The Good Old Days ID: [XXXX](https://www.goodolddays.net/en/diskimages/?id=XXXX)
    
    - Matches TDC Entry: [XXXX](https://puredos.github.io/tdc-browser/?/22/XXXX)
    
    ### Installation Options
    
    - Options (if applicable)
    
    How to run the DOSZ without the DOSC, if necessary.
    
    Configuration is contained in the DOSC instead of the DOSZ, so installation options do not matter. To play the game without the DOSC, users can run `XXXX` to produce `XXXX`.
    
    No options during installation.
    
    ### Official Patches
    
    Installed the official XXXX patch found [here](XXXX). Patch information.
    
    No official patch is necessary.
    
    ### DOSC Contents
    
    - Auto start
    - Configuration file
    - Copy protection patch
    - MT-32 sound option
    
    ### Installation Variants
    
    Install disks matching TGOD ID XXXX have been added as an installation variant.
    
    The Redump-verified CD-ROM has been added as an installation variant.
    
    The CD is required to play, so no installation variant is provided.
    
    No install media available.
    
    ### Digital Store Variants
    
    The GOG version is provided as a variant. DOSC information.
    
    The Steam version is provided as a variant. DOSC information.
    
    The GOG and Steam versions match and are provided as a variant. DOSC information.
    
    The GOG/Steam version matches the base, so no variant is provided.
    
    The game is not available on GOG or Steam.
    
    ### Unofficial Patch Variants
    
    XXXX patch has been added as a miscellaneous variant. Patch information.
    
    No unofficial patches were found.

When using the above template, I just remove every non-applicable line and then update the remaining ones with the specific information for the game being added. This covers the majority of things that come up when adding a game.

Once you've submitted your PR, the entry will be added to the Unverified DATs. A verification process is currently under development that will allow reviewers to run through a checklist and verify each entry for addition to the main DATs.