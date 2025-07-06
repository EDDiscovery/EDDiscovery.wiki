# Support

From EDD 19.0, EDD supports python plugins allow a python program to be a standalong GUI window or create a panel inside EDD which looks and acts as a native panel.

**You must have Python 3.13+ installed on your machine already to make this work.**

# How it works

Python support is added through EDD knowing how to launch and provision a python program. EDD and the python program communicate via the ZMQ protocol and exchange messages to convey information to the Python program and receive commands back from the program to affect UI elements.

A Demonstration Python Plugin is provided via the Add-On menu which demonstrates how this works.

[[/images/demopython.png|]]

# Interaction between the Python plug in and EDD

The ZMQ protocol is used between python and EDD to exchange messages. The demo plug in file edd.py has the python side of the ZMQ protocol, with functions that allow the plugin to start communicating with EDD and to receive data and send commands to it.

The ZMQ protocol is described in https://github.com/EDDiscovery/EDDiscovery/blob/master/EDDiscovery/UserControls/ExtPanel/ZMQInterface.txt

You should not need to understand the ZMQ protocol as edd.py wraps it into python.

This edd.py should be used as is in your plugin.

The demoplugin.py shows how edd.py can be called.  It starts by creating an EDD interface element, with the argv[1] containing the port to talk to EDD on. Then it uses the SendStart to ask for comms to EDD, passing its version number.  Then the demo plugin shows how to add a UI element, set some elements, then run the GUI.

The actual GUI is defined in UIInterface.act using the Action language. The action language dialog statements are described in https://github.com/EDDiscovery/EDDiscovery/tree/master/Docs  Pick the latest version.

The following sections describes the structure of the plugin.

# Plugin Files

In the ACTION folder of APPDATA (normally loaded from the EDD server) is an installation action .act file for the plugin.

This guides the installation of the plugin into the APPDATA\EDDiscovery\Plugins folder and allows the plugin to be visible to the Edit | Addons system

In the APPDATA\EDDiscovery\Plugins\<pluginname> folder is a set of files as follows:

* config.json Contains configuration for how to launch the plugin.

* <name>.act config.json names an .act file which creates the UI

* *.py A set of python files named by config.json to run the python plug in.

Together these allow a python plugin to run, and act either as a EDD user panel or as a standalone plugin.

# Installation Action File

In ActionFiles\V1 you need a action file for this plugin, which is the file which appears on the Manage Add on Dialogs, and describes this python plugin.

This action file needs to have the following statement types (with updated data):

```
ACTIONFILE V4

ENABLED True

INSTALL LongDescription="Description.."
INSTALL ShortDescription="Short name"
INSTALL Version=0.1.0.0
INSTALL MinEDVersion=18.1.0.0
INSTALL Location=Actions

REM Here we declare the plugin panel to EDD.  First is a unique key used by EDD to recognise a specific panel, unique to the plugin
REM then followed by the type which must be at present be EDDiscovery.UserControls.UserControlZMQPanel
REM then wintitle, refname (for DB), Description, icon filename (relative to plugin folder), Plugin Folder in AppData structure where config.json is located, Pop Out Only (True/False)
INSTALL PlugInPanel=DemoPythonPanelUniqueNameKey,EDDiscovery.UserControls.UserControlZMQPanel,"Demo Python Addon Panel",DemoPythonv1,"Demonstration of a python script interacting with EDD","snake.png","Plugins\DemoPlugin",false

REM We need to download the plugin, so from this github folder, download all files found in it to Plugins/...
INSTALL DownloadFolder=Plugins/DemoPlugin;Plugins\DemoPlugin
```

Then optionally OnStartup/OnInstall statements to present info to the user.

The plugin cannot call programs in this V1 action file, or any main action files, as noted above.

# Plugin Files

In the plugin folder named in the INSTALL act file (Plugins\DemoPlugin in the example above) is a set of files which consitutes the plugin.

## config.json

This file contains configuration on  how to launch the plugin:

The "Python" section is used to tell it that the panel is python and the launch parameters, and what modules should be installed if checkmodules.py fails:

* Version: "3.13" : Force this version of python to be used. Optional

* ModulesCheck: "modulecheck.py" : Run this module check script before running the python main program.

* Modules: [ "module1", "module2"] : If modules check fail, install this list of modules

* Start: "DemoPlugin.py" : Start this script

* CreateNoWindow : true/false : If true, no python window is created.  Default is false

The "Panel" section is used to configure the EDD form.

* SupportTransparency : True/False (Default false if not Present)

* DefaultTransparent : True/False (Default false if not Present)

* Hidden : True/False (False if not Present): If set true, hide the EDD pop out window when python connects.
  You must have PopOutOnly True set below in PlugInPanel ACT file in the V1 folder (see below). This allows a headless EDD panel to run a python plugin in GUI/Text mode, instead of using the EDD panel as the UI.

## Python Scripts

* DemoPython.py is the start script, mentioned in config.json, which gets executed at start.

  This should hook up using ZMQ to EDD using the port given in argv[1] then run.
  argv[2] gives a unique instance integer, which you could use if you want to save config for the panel instance outside of the EDDIF.Config system

* edd.py is the interface which connects python with EDD. It has many functions in it to get data and control the UI set up by UIInterface.act

  The API is described at the top of the file, followed by helper functions to perform the interface calls

* checkmodules.py is mentioned by config.json as the python file to run before edd.py, and allows you to check modules present before running.

  If it fails, you have the means to install modules using entries in config.json. Import all the modules across the whole project to check.  Use to ensure your python has the right modules.

* gridfill.py is a helper to demopython.py

## UI Action Scripts

Plugins use Action scripts to set up the UI.  You can have as many .act files as you want. One of them should have the EVENT onStartup, onStartup, "", Condition AlwaysTrue set up.

Action scripts for a plugin run in their own controller instance and do not interact with the standard action system or with each other.

* UIInterface.act must be present. This has the OnStartup Action script which gets run as the panel is created, so you can create the UI using action. See the action doc.  Also has helper programs for the python interface to produce various UI elements

* UIDialogExample.act this is an example Action dialog which the demoplug.py demonstrates using

## Graphics Files

Put as many graphics in as you want.  The Action dialog can pick them up for buttons etc.

In the demo example snake.png is used as a panel icon, referred to by the INSTALL PlugInPanel = option in the ACT file which describes the plugin. Also refered by the UIInterface.act to generate a graphic button


# Visual Studio Debugging files

In the demo plugin example, you'll find some visual studio debugging files used with VS2022 to allow it to debug the python plugin interactively. The *.sln and *.pyproj allow you to debug in VS the plugin

The prodedure is:

* In EDD, using -zmqport 5000 to force a debug port on the plugin and stop it autolaunching the plugin (ports <10000 do not autolaunch)

* Open the sln in visual studio 2022+ (make sure its the latest).

* Run EDD

* Make the python panel in the + panel selector, it will wait until the python program connects

* Run the python program in visual studio.  The program will connect to EDD and you can debug the plugin

