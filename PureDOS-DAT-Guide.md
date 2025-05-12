## Quest for DOS Support I: So You Want To Be A DATter

Welcome! If you're reading this guide, hopefully that means you're interested in helping out with the effort to implement DOS support for RetroAchievements. A bunch of folks have been hard at work creating the PureDOS DAT file, but there's still a lot more work to be done and any additional help is greatly appreciated! 

So why do we need this DAT file? Well unfortunately, DOS games don't work like most console games that come in the form of a single ROM file. They often contain tens or even hundreds of separate files in multiple directories, configuration files that change depending on user settings, and other unique intricacies that make it challenging to ensure everyone is playing from the same starting point. Fortunately, the DOSBox Pure core has been created, which plays DOS games from files contained in a DOSZ (zip) file and stores any new/modified files during runtime in a separate location. Along with an optional DOSC file for settings, this allows DOS games to be hashed by RA just like console ROMs. More information on DOSBox Pure can be found on its [GitHub page](https://github.com/schellingb/dosbox-pure).

In order for RA to have a valid set of hashes for DOS games, each game's file structure has to be manually added to a master PureDOS DAT file. That's where you come in. Quite a few games have already been added to the DAT, but there are thousands of DOS games out there and the only way they can eventually get achievement support is if they're in the DAT. Assistance in this effort will ensure a wide range of games are available for RA developers to create sets for.

The first step in helping out is to get access to the Discord. _(Discord link? Or contact info to request access?)_ The Discord channel is used for coordination and asking questions. The latest version of the DOSBox Pure core is uploaded to a channel there and you can get a link to the Google Sheet being used to track game additions. The spreadsheet will allow you to easily check which games have already been added as well as which games are being actively worked by other users to prevent duplication of effort.

Once you've selected a new game to add to the DAT, it is recommended to look up some information online about the game and running it in DOSBox. Here are some example pages to check out:
* [MobyGames](https://www.mobygames.com) - This site contains lots of historical information about games that will be useful during this process, such as developer name, year of release on DOS, patches, and details of releases and rereleases.
* [PCGamingWiki](https://www.pcgamingwiki.com) - See if there's a page for your game here, as sometimes they will contain information about running the game on DOSBox (such as what cycles the game runs best at).
* [DOSBox Compatibility List](https://www.dosbox.com/comp_list.php) - This site identifies how well games run in the latest vanilla version of DOSBox and the comment threads will often contain useful information on compatibility.
* [VOGONS](https://www.vogons.org) - This a forum dedicated to getting old games to run on new hardware. It is recommended to search here for any threads dedicated to the game you're planning to implement.

Now that you've looked up information about your game and running it in DOSBox, it's time to determine what source media you're going to use.

## Archive Sourcing

In order to make it easier for users to determine if they have compatible source media, we tie each of the DAT file entries to an archive source where possible. One of the first tasks when adding to the DAT is identifying which source to utilize. Certain sources tend to be more preferred than others. Below is a list of the generally-used sources, starting from the most preferred.

**Redump**

Redump is an effort to create an archive of game CD/DVD releases. Their website can be found at [redump.org](http://redump.org/). While CDs did not exist for a portion of DOS' lifetime, many older DOS games were later rereleased on CD. If possible, it is preferable to use these as an archive source as they tend to be the most up-to-date and widely-available versions of games. Find and note down the web address for the page of the specific disc being used. Generally, the latest (USA) version is used as a source, unless there are specific reasons not to (such as another version being more complete or compatible).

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

If a game is not archived on either Redump or TGOD, another possible source is the Total DOS Collection. Originally, TDC was just an archive of installed games in a ready-to-run format, but in the last few years they have been adding more installation media to their archive. Unfortunately, they do not keep a website of archive entries that can be referenced like Redump or TGOD. It is also difficult to use as a source because they do yearly updates to the archive that often change the names of entries. However, sometimes this is the only option available. If using TDC, try to use the latest version of the archive available and make note of the full name of the entry you're sourcing.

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

Once you've started the installation program, I recommend having a document program open alongside to take notes. You will need to keep a record of the exact selections you make while performing the install. Whether you end up needing this later will be determined at a later point, but you can save yourself the trouble of rerunning the installation later if you write it down now. Make note of the exact choices, such as `Select Sound Card: SoundBlaster Pro`.

Here are some typical installation options and how to handle them:
* Installation directory: This generally doesn't matter too much. You can just install to the default. The programs users build DOSZs with will sort files into the proper directories. You don't need to record this one in your installation instructions.
* Sound: In general, the "default" for sound selection will be SoundBlaster Pro if it is available. If there are issues with SoundBlaster playing, AdLib may also be used. If the game supports MT-32 sound, that can be ignored for now as it will be added as an option later in the process.
* Graphics: You should always select the best graphics and highest resolutions.
* Install size: This usually only appears for CD-based games. Initially, you should select the smallest install size. This will give you the minimum number of files required to run the game with the CD mounted. When attempting to get the game to run without the CD later, you might have to come back and try the largest install size.
* Joystick: Do not enable the joystick if given the option, as DOSBox Pure automatically converts controller inputs into mouse/keyboard inputs.

After installation, do not run the game. If it auto-runs after the install program, try to quit out as quickly as possible. The first thing you should do is to zip up everything in the base install directory where the game executable is. This will be your DOSZ and we want to keep the files exactly as they are after installation. Name the file in the following format: `GAMENAME (YEAR) (COMPANY).dosz`. GAMENAME should follow Chapter 2 of [The Official No-Intro Convention](https://datomatic.no-intro.org/stuff/The%20Official%20No-Intro%20Convention%20(20071030).pdf). YEAR and COMPANY can be found on the [MobyGames](https://www.mobygames.com) page for the game.

Next, you'll want to take a look at the files inside your DOSZ and determine which, if any, can be removed. (Note that you can just add `.zip` to the end of the filename to make it open as a normal zip file, but you'll need to remove it to run it in DOSBox Pure later.) Before performing this step, I would recommend making a backup of the full DOSZ, just in case you accidentally remove a necessary file. For files that can (generally) be safely removed, please refer to [this document](https://github.com/PureDOS/DAT/wiki/Dispensable-Files).

Lastly, you'll want to extract any configuration files (if present) to potentially move them to your DOSC. They will often have extensions like `.cfg` or `.ini`. One of the easiest ways to find them is to sort the installed files by date modified. In general, files copied from install media will retain their original timestamps, but configuration files will be new files written to the hard drive with a timestamp matching the time you installed the game. Remove the files you find and store them separately, as we'll need them in the next step.

If the game requires the CD to run, you'll need to convert the CD image to CHD format using the CHDMAN program and place it in a directory labeled `\CD` in the DOSZ. _(Need to add instructions for using CHDMAN)_

Now it's time to create the associated DOSC file for your game.

## DOSC Creation

To make it easier for users to run the DOSZ files, we use associated DOSC files for automation. They contain things like configuration files, core option settings, commands to run the game, copy protection patches, and more. Like DOSZ files, you can add `.zip` to the end of the filename to treat it like a regular zip file.

The core of a DOSC is the `DOS.YML` file. This file contains core settings and startup commands for your game. Detailed descriptions of options can be found in [the DOS.YML readme](https://github.com/PureDOS/DAT/blob/main/yml/README.md). For now, create a new file named `DOS.YML` and open it in a text editor. There are two lines you need to add initially (more will likely need to be added later when you start testing the game).

The first line will be for the CPU speed setting. DOSBox Pure will generally automatically set a CPU speed based on the year in the DOSZ filename. However, it has become standard procedure to include a specific CPU speed setting in the `DOS.YML` even if it is the same as the game's release year. For games from 1990 or earlier, add `cpu_year: XXXX` where XXXX is the year. For games from 1991 or later, use `cpu_max_year: XXXX`.

The next line will be your run command. Add `run_path: C:\GAME.EXE` where GAME.EXE is the executable or batch file that runs the game.

Once you've got those lines added, you can zip up the `DOS.YML` into a DOSC file with a filename matching your DOSZ (`GAMENAME (YEAR) (COMPANY).dosc`). Make sure the DOSC is in the same directory as the DOSZ.

Next, it's time to begin testing your game in DOSBox Pure.

## Testing



-----

Testing
 * Intro
 * PureDOS core in RetroArch/RALibretro
 * What/how much to test
 * Running without the CD
 * Running the DOSZ without the DOSC

Updating Your DOSC
 * Intro
 * run_input
 * Sound options
 * Language options
 * Copy protection

Variants

Documentation
 * Intro
 * PR template

Creating PRs (?)

Updating PRs (?)