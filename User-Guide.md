pyfa, short for Python Fitting Assistant, is a standalone application able to create and simulate fittings for EVE Online with a very high degree of accuracy. While pyfa strives to be intuitive, this document lays out a quick how-to for a variety of features. The layout of pyfa is somewhat similar to the popular closed-source project EVE Fitting Tool (EFT), however there are several key differences that may take some users aback. This document assumes basic knowledge of EVE, and is written keeping in mind EFT users that are migrating. 

**Please note, this document is current as of v1.1.22**

### Main Window

![Pyfa main window](imgs/mainWindowEdited.png)

pyfa's main interface is broken into 5 main parts, as described below. EFT users will note lack of MDI (Multi Document Interface) where each open fit has it's own window. pyfa utilizes a tab-based design, making for a cleaner interface.

1. Browser (market/ships/fits)
    * Market - Search for all your modules / implants / ammunition here. The search bar accepts partial names, such as "arm expl II" now finds "Armor Explosive Hardener II". Below there are options to toggle certain groups of items. Looking to limit your search to only Faction or Officer? Ctrl+Click the corresponding buttons at the bottom.
    * Ships - Browser for all usable ships in the game. At the top is a navigation bar which shows some options including a search, which will search both ships and personal Fitting names. The ships browser has 3 stages: Groups, Ships, and Fits. The group stage shows the different types of ships available - from Assault Frigates to Titans. Clicking on a group goes to stage 2 and shows all the ships within that group. In the ships stage you can narrow the races displayed via icons at the bottom. Clicking on a ship takes you to stage 3: the fitting stage, which shows all the different fittings for that specific ship (if there exists no fittings for this ship, you're asked to provide a name for a new fit). Stage 3 provides options such as new fit, rename fit, etc. Selecting a fit opens it in the Fitting window
2. Fitting window - Shows the modules applied to the currently selected fit., including per-module stats and charges.
3. Additions pane - Anything related to the fit that is not strictly a module can be applied and viewed here, including Drones, Implants, Boosters, Projected effects, and Fleet Boosting, all described later
4. Stats pane - Nitty-gritty of a fit, showing fitting requirements, resistances, DPS, Capacitor utilization, etc. 
5. Character information - each fit is assigned a character, whose skills are applied to the stats of the fit. The character selection pane also allows for quick-update of API (if applicable) and an icon that visually indicates if you possess the skills to fly the ship/modules.


## Character Setup
How to create a character and supply API information

## Additions Pane
Discuss how fleet boosting works, projected (modules, fit), etc.

## Stats Pane
Reload time, sustained cap (wtf does this do, does anyone know), damage profiles

## Preferences
What are all the different options?