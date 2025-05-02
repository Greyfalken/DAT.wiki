## Quest for DOS Support I: So You Want To Be A DATter

Welcome! If you're reading this guide, hopefully that means you're interested in helping out with the effort to implement DOS support for RetroAchievements. People have been hard at work making this happen, but there's a lot more work to be done and any additional help is greatly appreciated.

Why do we need the DAT file? Well unfortunately, PC games don't work like most console games that can easily be packaged into a single ROM file. They often contain tens (or even hundreds) of separate files in multiple directories, configuration files that change depending on user settings, and other unique intricacies that make it challenging to ensure everyone is playing from the same starting point. Fortunately, the DOSBox Pure core has been created, which plays DOS games from files contained in a DOSZ (zip) file and stores new/modified files in a separate location. Along with an optional DOSC file for settings, this allows DOS games to be hashed by RA just like console ROMs. More information on DOSBox Pure can be found on its [GitHub page](https://github.com/schellingb/dosbox-pure).

In order for RA to have a valid set of hashes for DOS games, each game's file structure has to be manually added to a master DAT file. That's where you come in. Quite a few games have already been added to the DAT, but there are thousands of DOS games out there and the only way they can eventually get achievements is if they're in the DAT. Assistance in this effort will ensure a wide range of games are available for RA developers to create sets for.

The first step in helping out is to get access to the Discord. (Discord link?) The Discord channel is used for coordination and asking questions. The latest version of the DOSBox Pure core is uploaded to a channel there and you can get a link to the Google Sheet being used to track game additions. The spreadsheet will allow you to easily check which games have already been added as well as which games are being actively worked by other users to prevent duplication of effort.

Once you've selected a new game to add to the DAT, the next step is to identify an archive source.

## Archive Sourcing

In order to make it easier for users to determine if they have compatible source media, we tie each of the DAT file entries to an archive source where possible. One of the first tasks when adding to the DAT is identifying which source to utilize. Certain sources tend to be more preferred than others. Below is a list of the generally-used sources, starting from the most preferred.

### Redump

Redump is an effort to create an archive of game CD/DVD releases. Their website can be found at [redump.org](http://redump.org/). While CDs did not exist for much of DOS' lifetime, many DOS games were later rereleased on CD. If possible, it is preferable to use these as an archive source as they tend to be the most up-to-date and widely-available versions of games. Find and note down the web address for the page of the specific disc being used. Generally, the latest (USA) version is used as a source, unless there are outside factors preventing it.

### The Good Old Days (TGOD)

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

### Total DOS Collection (TDC)

If a game is not archived on either Redump or TGOD, another possible source is the Total DOS Collection. Originally, TDC was just an archive of installed games in a ready-to-run format, but in the last few years they have been adding more installation media to their archive. Unfortunately, they do not keep a website of archive entries that can be referenced like Redump or TGOD. It is also difficult to use as a source because they do yearly updates to the archive that often change the names of entries. However, sometimes this is the only option available. If using TDC, try to use the latest version of the archive available and make note of the full name of the entry you're sourcing.

### Other Sources

Between Redump, TGOD, and TDC a lot of DOS games are covered. Of course, there will always be outliers due to the nature of old games and potentially lost media. Other sources that may be used include certain users on Internet Archive doing archival work or foreign websites that have archives of non-English games. In general, if the website provides the capability to download a commercial game, the link cannot be provided in the DAT. You may reference where you sourced it from in your Pull Request on GitHub, but do not provide a link there either.

The exception to this is freeware. If a game has been released as freeware, you do not have to use any of the sources mentioned above. You can just link to the official page where it can be downloaded (or a fan page if the official site no longer exists). Note that "abandonware" is not actually a thing and a game is only considered freeware if the original publisher has designated it as such.

### Special Note: eXoDOS

eXoDOS is another DOS archival effort, but it is effectively a pirating project. Do not reference eXoDOS as a source for PureDOS.

After you have identified an archive source, you are ready to install your game and begin the DOSZ creation process.