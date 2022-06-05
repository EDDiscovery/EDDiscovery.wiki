EDD 11.0+ supports a web server.  This can serve pages to your tablet, laptop or local browser.

Note from 12.1+ you will need a browser which supports the javascript ES6 standard. [Check Compatibility here](https://caniuse.com/?search=es6)

Enable this feature in [[Settings|Using the Settings Panel]].

This feature has been tested on Windows/Chrome, Windows/Firefox and Android/Chrome.  

There may be rendering issues on other browsers or on other hardware as browser's implementation of HTML/CSS is not uniform.  Always use the the latest version of your browser.

# Turning On Web Server

By default web server is off.  To enable, go to the settings page, and enable it with the enable box inside the web server section.

EDD will ask you if you wish to set up a windows firewall rule to allow this feature to work.  By default, without this rule, EDD won't see connections from external devices to your PC, as the firewall will block them.  You only need to do this once per port number.  Once you've done it on a particular port number, you don't need to repeat it again.

his has been tested to work on windows 10 in both normal user mode and as an administrator.  If your running as a normal user windows will ask you for the password of the admin/superuser to allow the operation to complete.  T

EDD will then add the firewall rule to windows allowing TCP connections to EDD on the port specified.

If you are running another type of firewall you'll have to do this manually.  Set up a inbound rule to allow TCP traffic on the port number to go to EDD.

If EDD webserver is not working from a tablet, its because the firewall rule has not been set up and the program is not seeing the TCP connection.

If you previously used the webserver on a port in administrator mode, and now want to use it in normal user mode, you will have to change the port number to make EDD retry the above procedure.

For the grid buttons to work, you must be running EDD on the same computer as Elite, and you must have Elite control bindings have a keyboard key assigned for each function you want to use on the grid.  If you normally have a joystick to do that function (say deploy hardpoints) you need a key also bound to that function. EDD will read your keybinding file for configuration so it knows which key to press.

# Journal Page
This shows the journal view and the current status (like the system info panel).

[[/images/BCQHkCu.png|]]

The journal view can be scrolled up and down.  Clicking on the event image changes the status to that entry.

#  Status Page

This shows the current status and a set of icons describing the state. At the bottom are action buttons where you can send orders to EDD to perform actions, such as landing gear down, lights on, etc.

NOTE: You won't see status icons until Elite is running, as it bases the icons it shows on Elite's current game state.

The icons change dependent on the game mode.

## In Supercruise:
[[/images/QBfV3Ww.png|]]

Indicators: Docked, Landed, Shields, In Wing, Fuel Scooping, Low Fuel, Heat Damage, In Danger, Being Interdicted, Charging FSD, FSD Cooldown

Actions: Lights, Hardpoints, Supercruise, Supercruise/Jump, Orbit Lines, Previous Target, Next Target, Target Next System in Route, Previous fire group, Next Fire Group, Increase Systems Power, Increase Engine Power, Increase Weapon Power, Balance power, Galaxy map, System map, Take picture.

## In SRV:
[[/images/mirb5Ho.png|]]

Indicators: Under ship, low fuel, Shields

Actions: Handbrake, Turret, Drive Assist, Lights, Recall Ship, Increase Systems Power, Increase Engine Power, Increase Weapon Power, Balance power, Galaxy map, System map, Take picture.

## In Normal Space:
[[/images/OYc34DR.png|]]

Indicators: Docked, Landed, Shields, In Wing, Low Fuel, Heat Damage, In Danger, Charging FSD, Mass locked, FSD Cooldown

Actions: Landing Gear, Lights, Flight Assist, Hardpoints, Cargo Scoop, Night Vision, Boost, Shield Cell, Chaff, Heatsink, ChargeECM, Supercruise, Supercruise/Jump, Orbit Lines

Line 2: Previous Target, Next Target, Highest Threat, Previous Highest Threat, Next Highest Threat, Previous subsystem, Next subsystem, Previous Fire Group, Next Fire Group, Increase Systems Power, Increase Engine Power, Increase Weapon Power, Balance power, Defensive Behaviour

Line 3: Agressive Behaviour, Focus on Target, Hold Fire, Hold Position, Follow me, Request Dock, Open orders, Galaxy map, System map, Take picture.


# Grid Page
This shows the status icons and action buttons from the status page, but larger, and easier to hit on a tablet. This page acts as a super Roccat style grid with interactivity with the game.

[[/images/oTLfs2a.png|]]

# Additional In Wing Buttons

You can target wingman 1 to 3, target the wingman's target, and target his next system.  These appear only when in wing.

[[/images/sca5CD9.png|]]

# Scan Display (12.1+)
Display the same image as the scan panel

# Scan Grid Display (12.1+)
Display the same grid of star data as the scan grid panel

# Text Display (12.1+)
Shows the recent texts

# Mission Lists (12.1+)
Shows the list of current and past missions.

