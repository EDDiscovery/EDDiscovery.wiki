The settings panel configures operation of EDDiscovery.

[[/images/Vaw6TI9.png|Settings page]]

The page is split into the following sections.

# Commanders
This grid shows you information on the list of commanders that EDDiscovery has stored information on.

It also allows you to edit the configuration of a commander and add or delete commanders.

See the topic [[How EDDiscovery Works|How EDDiscovery Works]] for information on how EDDiscovery discovers and creates new commanders. You can add a new commander manually, but that is not normally required any longer as EDDiscovery will make a new commander if it sees one in your journal logs.

You can manually delete a commander. Note if a new journal file is scanned and it finds that commander again, it will be auto recreated.

Clicking on Edit or Add will take you to the settings screen

[[/panelimages/commandersettings.png|]]

Here you can configure:

* Commander Name: Only if you are adding a new commander. 

   * For PC users, commanders are normally automatically found by reading the journal records, found in c:\Users\<user>\Saved Games\.., so you don't normally add them manually. Only if you are running EDD on a second PC where you want that PC to read journals from the Elite PC would you manually add a commander, with the same name as your game account.
   * For Console commanders, you would use this to give an EDD specific name to the commander, see below

* Journal Location: PC users only. You should normally leave the journal location set to the default saved games folder which it will fill in from finding your commander in the default journal location (see above). You should only change this if EDD is running on a second computer, and you need to point EDD at a share so it can see the journal files on the Elite computer.

* Console Commander.  This is only clickable on adding a new commander. To make a console commander (one which works with your XBOX or PS account):

   * First make a new commander (Add commander above)
   * Give the commander a name (name does not have to be synchronised with the account name), 
   * Tick the console commander box 
   * You MUST log into Frontier CAPI to allow EDD to download journals for your commander from Frontier.  Otherwise, you will not see anything!
   * Click on any other option to send this data to other services
   * See the video on 12.0 at https://youtu.be/frG6lBAiLcg

* EDDN Integration: Select if you want to send information to the EDDN network (which you probably do if you like using EDDB etc since they rely on our data feeds)

* EDSM Integration: If you want to send your travel history to EDSM, you need to enter your EDSM Commander name, EDSM API key [[EDSM Integration|EDSM Integration with EDDiscovery]], and choose the sync directions you want to use.

* Inara Integration: To integrate EDD with [[Inara|Inara integration with EDDiscovery]], fill out this section. 

* Frontier Companion API Integration.  See the 12.0 release video. For PC users, Login to allow EDD to download the market data on a station automatically on docking.  For Console users, Login to allow EDD to download your journals from Frontier.

* ED Astro Integration: If you want to automatically send FSS information to ED Astro, you need to tick the box to allow this data to be sent (not shown as new).

* IGAU Integration: If you want to automatically send codex information to IGAU, you need to tick the box to allow this data to be sent.


* Commander specific options.  Where your home system is, where to open the map map on, the default zoom of the map, and the default colour to use for 3d map route traces.

# Theme

See [[configuring ED theme|Configuring the look of EDDiscovery]] for how to change the look of EDDiscovery

# History Options

* Number Rows Latest Entry Highest: By default 1 is the latest entry. If you prefer it the other way around, click this.

* Display Game time instead of local time: Display UTC game time instead of your local time.

# Web Server

* Settings for the web server.  This allows configuration to enable or disable the web server, to set theTCP port to serve on, and a test button which launches your browser on the web page.  See [[Web Server|Web Server]]

# Interaction

* Key to Activate transparent windows : If you have the window set to no response when the cursor hovers over it (via the 'T' control on the top right) you need to press a key to get the window to activate.  Define the key here.

# Memory

* Only read essential Entries : If you have a very large history, EDD can go slow due to the effort of reading it all.  Use this to indicate that only essential entries older than X days should be loaded.  Default is disabled.

* Define essential items - define what you mean by essential items.  Using nothing means that EDD will only read entries up to the time limit above.  This allows you to limit memory usage.

# EDSM Control

Downloading data from this service for star database takes bandwidth and disk space.  Here you can limit this.  

* Turn on/off star data download : If disabled, no EDSM downloads takes place

* Galaxy Select : Indicate which areas of the galaxy to store from data obtained from EDSM.  This will limit your disk space usage.

An example is to download the whole data from EDSM say on Wifi then turn off the data feed if using a bandwidth limited service (4G) etc.

# Window Options

* Show notification area icon : show a notification icon in the notification area.

* Minimize to notification area icon : when minimised, don't show a task bar icon, instead just show a notification area icon.

* Redraw the screen during resizing : turn off if you have a 80486!

* Keep on Top: Keep window on top

* Panel List Sorted Alphanumerically: Instead of in groupings. Effects drop down panel lists and the selector tab.  You need to restart to make this apply everywhere.

# Language

Use to select another EDD language.  Note not all languages have everything translated. See [[Translations|Translations]].

# Advanced

Active the [[Safe Mode|safe mode]] screen to allow special operations.

# Screenshots

The screenshot area allows you to configure EDDiscovery to automatically recognise screenshots taken either inside Elite Dangerous (F10) or via Steam, and convert and rename them into another format.  Additionally you can crop them if required.

The [[log|Using the EDDiscovery Log Panel]] during start up tells you what folder and file type it is scanning for, and after every screenshot tells you it has converted it.  Use this to check the system is working.

Screenshot previews are available in EDD by the [[screenshot panel|Using the Screenshot Panel]].

The master options are directly on the setting page:

* Auto convert: turn on/off screen shot system

* Remove original image after conversion: Select to delete the original screenshot (do not use for steam).

* Mark High Resolution Files: Add a marker to show in the filename its Hi Res (ED Screenshots only)

* Copy to clipboard: Copy the image directly to the clipboard, so you can paste it into other programs

Click on Configure to get to the detailed configuration dialog:

[[/images/QTrEXwY.png|Configure Screenshots]]

Here you can set:

* ED/Steam Screenshot folder: Set this to the correct folder. See below.

* Store Converted Pictures: Where to put the files after conversion.

* Scan For: What files to scan for. Select BMP for ED launcher/ED, JPG/PNG (as selected by steam).

* Save As: What format to put the files in (note BMP cannot be used if the converted pictures folder is the same as ED screenshot folder)

* In Sub Folder: Option to store the file in a subfolder of store converted pictures, which different naming schemes.

* File Name Format: Use the drop down to select your preferred naming schema.

* Crop Image (and the settings): Cut the image to these specification.

## To select scanning for BMPs from Elite Dangerous F10 button

The correct folder for screenshots taken with Elite Dangerous is c:\users\<user name>\Pictures\Frontier Developments\Elite Dangerous.  Replace <user name> with your user name. Do a test screenshot and them ensure that .BMPs are in there from ED.

Save as JPG, PNG etc.  Do not select BMPs if the two folders are the same.

## To select scanning for Steam, you set up as follows:

Select Scan for JPG or PNG, dependent on your steam F12 settings. The correct folder depends on where you store your steam game files, but it should be Steam root folder/userdata/steam ID/ED ID/screenshots.

Save as JPG, PNG etc into a different folder than above. Do not delete the originals.









