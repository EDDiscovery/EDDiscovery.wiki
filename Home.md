# Current Version

New! Check out our [[Youtube Videos|https://www.youtube.com/channel/UC6CMbualdRleR47ocYPnokg]] series for help on using EDD. More videos to come!

Note we also produce [[EDDLite|https://github.com/EDDiscovery/EDDLite/wiki]] - EDDiscovery's little brother, which is quick and fast, with minimal memory and processor impact.  This has a targetted set of functionality. Check it out!

To get the latest release, click on [[Download the latest version|https://github.com/EDDiscovery/EDDiscovery/releases/latest]] and scroll down to the bottom of the page, and download the .exe installer version (unless you want to have your program and data in the same place, in which case you can just unzip the .zip version into your chosen folder).

See [[Release Notes|https://github.com/EDDiscovery/EDDiscovery/releases]] for the release history.

[[Click here for an install video on how to install EDD|https://youtu.be/gQZCNC5Amn0]]

[[Get help and advice on our Discord|https://discord.gg/uBq3UHq]]

For the adventurous, you can find out how to [[Build EDDiscovery yourself|6.1 Building and developing EDDiscovery]] so you can tweak your EDD to your preference or contribute new code to the project.

Quick link for panel help is [[here|1.1 Panels]].

# Troubleshooting
Problems running it? Crashing? Too much Memory? See the [[FAQ|FAQ]] and [[Reduce Memory Usage|Reducing memory usage]]

# EDDiscovery - What is it?

You play Elite Dangerous and have heard of EDDiscovery - and ended up here.  So what _is_ it?

In short it's a 3rd party tool that can track your Elite Dangerous travels, combat, trading, rank etc.

EDD works on the PC.  You can install it on your Elite PC, or on another laptop and use a share to obtain journal information from your Elite PC.  For Console commanders, you can run it on a laptop and configure it to download journal information from the Frontier servers (see See [[Settings Panel|Using the Settings Panel]]).

EDD also works (with limitations) on Linux using Mono (see [[Linux and EDD|6.2 Linux and EDD]])

EDDiscovery gives you the following major features:

* [[Shows your ED History|Using the History Tab]]
* [[Shows your current Materials State|Using the Materials Panel]], [[Commodity State|Using the Commodities Panel]], [[Mission Lists|Using the Missions Panel]] and many other [[panels|1.1 Panels]] exist to provide other information
* [[Plan your Expeditions|Using the Expeditions Panel]]
* [[Has a 3D map of the galaxy|Using the 3D Map]] showing travel history and data from EDSM to aid your journey through the Elite Dangerous galaxy.
* [[2D map|Using the 2D Map]]
* [[Roccat Style grid/Web browser support|EDD-Web-Server-(Roccat-Style-Grid)]] - use your tablet to display status and control the ship using a Roccat type grid.

EDDiscovery supports [[add-ons|Using the manage Add Ons Menu]], which give you the ability to:

* [[Vocalise Elite Events as they are received |2.1 Voice Packs]]
* [[Control EDD using your voice using the Free Voice Control pack|2.2 Free Voice Control]]
* [[Keyboard shortcuts to control EDD|2.3 Using key packs]]
* Read and vocalise [[joystick inputs|2.4 Using the JKM Pack]]
* Place information on [[OBS|2.6 Using the OBS Pack]]
* Play [[MP3s when an event occurs using the soundblaster pack|2.7 Using the SoundBlaster Pack]], plus others.
* Get commands from the Elite local Chat interface using the [[Chat Console|2.5 Using the Chat Console]]

EDDiscovery supports extending its operation using [[3rd party DLL's|5.1 Extending EDD with DLLs]]
EDDiscovery supports [[Python plugins|5.2 Python Plugins]]

EDDiscovery has been [[Translated|Translations]] into a few other languages.  You can change the language you want to see on the [[Settings Panel|Using the Settings Panel]].

EDDiscovery integrates with our partner Elite 3rd party developer tools:

* [[EDSM|3.5 EDSM Integration with EDDiscovery]]
* [[Inara|3.7 Inara integration with EDDiscovery]]
* [[Spansh|3.2 Spansh Integration with EDDiscovery]]
* [[IGAU|3.6 IGAU integration with EDDiscovery]]
* [[Coriolis|3.4 Coriolis integration with EDDiscovery]]
* [[ED Shipyard|3.3 ED Shipyard integration with EDDiscovery]]
* [ED Astro](https://edastro.com)
* [[EDDN Network|3.1 EDDN-Integration-with-EDDiscovery]] : Run by [EDCD](https://edcd.github.io/), this distributes information on shipyards, markets, stations, scans to the EDCD community (EDSM, EDDB, etc).
* Cannon community.

Use [[the Settings Panel|Using the Settings Panel]] to configure these options.

Here's an example of the history page using the [[ED Theme Elite Verdana|1.2 Configuring the look of EDDiscovery]], EDDiscovery supports themeing the user interface to your specification.

[[/images/intropic.png|]]

The main user interface of ED consists of (from top):

# Menu Bar
[[Menu Options|1.3 Menu Options]] for some quick access functions and to run housekeeping functions which seldom need executing.

# The Toolbar.
* Commander: use to select which commander to display information about, or Hidden for entries you have hidden.
* Refresh: causes EDDiscovery to recheck the journal files
* [[Profile|1.4 Profiles]]: Change to another profile or define new profiles. A profile holds all your setup of EDD such as which panels and pop outs, and their configuration settings.
* [[2D Maps|Using the 2D Map]], [[3D Map|Using the 3D Map]]: open maps
* EDSM Sync: (Removed in 11.10 as now not needed). If you've configured EDSM sync in [[Settings|Using the Settings Panel]] then this causes EDDiscovery to upload logs to EDSM.
* Panel Selection Icon/List : Pop out a panel to another window
* Manage Add-Ons : install new add-ons
* Edit Add-Ons : edit or disable add-ons.

The toolbar can be instructed to roll up or stay expanded. When the mouse hovers over the toolbar, a pin on the far right (not shown) will show and you can either pin or unpin the toolbar.

# Panels
[[Panels|1.1 Panels]] are the basic UI building block of EDDiscovery. There are many (>50) panels, each one dedicated to a specific task or information display. Panels can be displayed in a tab, as part of the [[History Tab|Using the History Tab]] or popped out in a stand alone window (see the toolbar).  A [[Grid|Using the Grid]] or [[Splitter|Using the Splitter]] panel can contain other panels to allow you to set up a configurable set of panels.  See [[Panels|1.1 Panels]] for help on how to control the transparency of some panels.

# Tab Pages
A set of tab pages are shown below the toolbar.  You can add or remove tabs (containing a panel) to the program by right clicking on the menu toolbar and selecting or removing a tab. You can rename tabs. The only mandatory tab is the [[History Tab|Using the History Tab]] as the program must have at least one [[History Grid|Using the History Grid Panel]] present to work.

By default, at first run, EDDiscovery presents the user with a set of tabs containing the following panels: [[History Tab|Using the History Tab]], [[Route Panel|Using the Route Panel]], [[Expedition Panel|Using the Expeditions Panel]], [[Settings|Using the Settings Panel]]

The tab you were on is remembered after exiting the program and selected next time you run.  You can have multiple versions of the same panel present on the tab line.

If you have removed the [[Settings|Using the Settings panel]] by accident or just want it back, you can either right click the menu bar to add it back on, or using the Tools | Settings option.

# Right Clicks

Using right clicks to configure grids in panels is common on panels.  Not all panels use right clicks, but a lot do.  Also, right clicking on column headers is widely used to allow a column to be hidden.

# Other Information

[[Command Line Options|1.5 Command Line Options]] exist to control how EDDiscovery starts and where data is stored.

You can learn how [[EDDiscovery works with Elite Dangerous|1 How EDDiscovery Works]] here.

See the sidebar to the right for other topics.

# Images:
Some images are screenshots from Elite: Dangerous © 2012-2017 Frontier Developments plc. All rights reserved.