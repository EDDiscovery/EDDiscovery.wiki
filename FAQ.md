# Use an SDD to host EDD

* For optimal performance with the system DB, containing many millions of stars, you should use an SDD to store it.  If your C: is an SDD and you use the standard installer, your good.  Or use the portable version and copy it to the SDD drive.

If your putting the program on a Hard Disk Drive (not an SDD), select a smaller area of the galaxy to load, say just the bubble to start with. 

# Moving EDD to a new computer

* Install and run EDD on the new computer, don't select any stars to load
* Once its settled, quit EDD.
* Go to %APPDATALOCAL%\EDDISCOVERY on your original computer in windows explorer
* Copy the EDDSystems.sqlite and EDDUser.sqlite files to your new computer in the same location - overwrite the ones there.
* If your not running Elite on the same computer as EDD, you'll need to go to settings, edit your commander, and point the journal path (normally empty) to the share which has the elite journal files in it, on your elite computer

# SQLite problems
* Where is shows an error with SQLLite in the text, are mostly likely caused by a fault in the databases held by EDD in your appdata folder.  This can sometime occur if EDD was not shut down properly, or the computer crashed, etc
* Sometimes it due to the user DB. But generally its a system DB problem.  They are both stored in your %LOCALAPPDATA%/EDDiscovery folder for a normal install.  You can delete the system DB by holding down shift during launch and using the safe mode menu.  Deleting the system DB just means a re-download from EDSM and you don't lose any personal data
* You can, if you have all the journals still available, and you don't care about entries recorded before ED 2.2, and you don't mind losing you notes/settings, delete the user DB as well in extremis.

# Reduce memory usage
* Reduce the number of tabs and pop outs you display - each one takes memory
* Reduce the age of the history displayed - say set it to 1 month.  This will reduce its usage
* Reduce the amount of history loaded into memory by EDD from the journals.  Use the settings page, Memory section. Select (Essential) Entries to Read: >7 days old. All entries younger than 7 days old is read, only essential entries greater than 7 days old into memory.  To further save, use the Essential entries box to select only loading jumps. This will reduce memory considerably.

# Can't see the main window
* Hold down the Shift key when starting ED Discovery and a [[safe mode dialog|Safe Mode]] will appear.  Choose the option to not load positions, then click run. The EDD Windows will go to their default positions. Command line option -norepositionwindow does the same.

# You've set the theme colours do you can't see the text! 
* Hold down the Shift key when starting ED Discovery and a safe mode dialog will appear.  Choose the option to not load the theme, then click run. The EDD Windows will go to their default windows theme.  Command line option -notheme does the same.

# Can't see a pop up.. 
* See [[Menu Options|Menu Options]] for options under Tools to reset your panel visibility.

# Configuration Options
* Check out [[Configuration Options|Configuration Options]] for options that you can configure ED Discovery on start up.

# Geo/Bio Signals
* Can EDDiscovery show details of geological/biological signals reported by the FSS?  Unfortunately these are not recorded in the journals so EDD doesn't have that information.  We all want it too and if FDev include it then it will definitely be incorporated into EDD shortly afterwards.

# Voice Recognition Not working?
See [[Free Voice Control|Free Voice Control]] for tips on how to configure windows to make it work with voice recognition.

