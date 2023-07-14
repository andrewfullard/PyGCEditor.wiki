# Empire at War Expanded File Structure

Because Empire at War Expanded consists of several projects with overlapping content/underlying systems, to prevent work being done repeatedly for the same effects, rather than having multiple copies of the same files per mod, the mods are structured in a series of stacked mods, loaded on top of each other. Content is stored in the highest-level folder where it can universally be used. 
The way this is structured is as follows:

<img width="345" alt="image" src="https://github.com/andrewfullard/PyGCEditor/assets/7607332/beebe9fc-6836-4606-8057-9ec58f908554">

The GC Editor (at least currently) does not work off of this structured system. Instead it works off of a standalone, compiled version of each mod, made by taking the Leftmost folder first (XML and LUA scripts only), and then copying the folders over that along the path to the mod's named folder in order, to overwrite any "generic" versions of files with mod specific ones.

ie, to make a workable folder for Thrawn's Revenge to be worked on in the Python GC Editor you would:
1. Copy the EaWX folder
2. Copy the CoreSaga Folder over that
3. Copy the Thrawn's Revenge folder over that

Resulting in one complete mod folder. The game does not require this to be done, as we're able to run stacked mods.

***

## EmpireatWarExpanded
This submod is the basis upon which all core functions of the mod are built. Anything which is used by every mod, or is conssistent between mods, is stored here. 

Editor-relevant content:
* Planets
* Trade Routes

### Fall of the Republic / Thrawn's Revenge / Revan's Revenge

These are the specific content of the mod, which is not shared with any othermods/projects.

Editor-relevant content:
* Units / Structures
* Factions
* Galactic Conquests

### CoreSaga

Thrawn's Revenge and Fall of the Republic share certain content because of the time they're set in, which they don't share with Revan's Revenge. In order to avoid having to keep a copy of the assets in each mod's folder, while also avoiding having Revan's Revenge get extraneous assets (which would happen if they were instead kept in Data, the CoreSage folder exists, containing those shared assets, loaded between EaWX and FotR/TR. As Revan's Revenge is on its own and doesn't share any major bits of content with one mod that isn't shared by all mods (which can then go in the core EaWX folder), it simply goes from EaWX to Revan's Revenge.

Editor-relevant content:
* Units / Structures

***
