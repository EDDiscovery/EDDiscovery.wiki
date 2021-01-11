The voice synthesizer default menu allows you to define the voice, volume and rate to use:

![synth](http://i.imgur.com/1bokxnu.png)

You can select the voice to use, and apply effects to the voice to make it sound slightly different.

![](http://i.imgur.com/eUsOpjU.png)

The windows default voices are of varying quality.  You must have the voice pack installed for this to make any effect.

More voices can be purchased online.  Ivona voices which are commonly used since they are compatible with SAPI 5 interface and can be purchased from www.textaloud.com individually.  Voices must be SAPI 5 compatible to be used with EDDiscovery.

Beware free sound packs - they come in .exe installers and who knows what else is being loaded.

# Adding more Windows 10 core voices to EDD:

This is a registry hack - **use at your own peril. ** This enables core voices to be shown in SAPI clients like EDD.

Open regedit in admin mode (windows start, type regedit, right click on registry editor and run as administrator), 

Go to Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech_OneCore\Voices\Tokens and list all the voices.

Export your voice to a .reg file - right click on a node (MSTTS_V110 etc) and export to a file. Call it after the voice name.

Use notepad++ to edit the .reg file, and edit any occurrence of Speech_OneCore in the HKEY_LOCAL_MACHINE lines to  to Speech:

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech\Voices\Tokens\MSTTS_V110_enCA_RichardM]
@="Microsoft Richard - English (Canada)"
"1009"="Microsoft Richard - English (Canada)"
.. etc

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech\Voices\Tokens\MSTTS_V110_enCA_RichardM\Attributes]
.. etc

```

Import back into the registry - File | Import | point and import the file.

You should see the new voice under Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Speech_OneCore\Voices\Tokens\

This now should be available to EDD.  Run EDD, and with the speech pack installed, click on Add-Ons and click on NPC Voice Select.  Click to enable it as an NPC voice. Or use Add-Ons Voice Synthesis Configuration to make it your default speech engine.
