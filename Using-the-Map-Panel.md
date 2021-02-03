# Map Panel

### Overall description

The Map Panel is a 3D representation of the neighborhood of the current highlighted system. It do not replace the galaxy 3D Map neither the galaxy 2D Map: it's main purpose is to aid during exploring uncharted areas, or during investigation regard stars grouping, clusters, special formations or xenon-archeology.

![Map Panel center on Sol](https://i.imgur.com/b2yBAms.png)

***

### User Interaction

The Map itself can be **rotated**, while moving the mouse pressing the first button, which allow a comprehensive view of the stars positions and relative distances.

Beside that, it can be **zoomed** (using the mouse scroll wheel), through an array of predefined ratios, from 1:1 up to 10:1. 

There's also a context menu (accessible from the third mouse button) which let the user go straight to the preferred zoom ratio, and to reset the map to its default size and position or center it to the panel window.
The same menu also has an about item, which display usage instructions.

The Map can also be **panned**, while zoomed, moving the mouse while pressing the middle button.

A tooltip is display when hovering, showing the name, number of visits and distance from current system.

[[/images/QSASP9X.png|Imgur]][[/images/mgRtJlv.png|Imgur]]

### User Defined Parameters

There are some parameters which can be tweaked by the user: minimum and maximum radius, and maximum numbers of systems. 

* The maximum radius controls the sensitivity of the map; only systems inside the maximum range are showed.
* Similar to the previous, the minimum radius permit to define **shells**, so only systems which reside between the two ranges are showed.
* The max items slide let the user choose how much systems are processed by the Distance Computer (shared by the Plot and Star Distance panels), so to tweak for slight better performance in heavily dense galactic regions.



