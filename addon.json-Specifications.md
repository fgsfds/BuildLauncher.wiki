# Addon Descriptor Specification v1.0
Based on [https://lerppu.net/db64/#Addon-Descriptor-Specification-v1-0](https://lerppu.net/db64/#Addon-Descriptor-Specification-v1-0)

This page lists all available tokens for version 1.0 of the addon descriptor, as well as their meaning.

New tokens may be added in future versions based on requirements and user feedback.

### `id` Addon Identity
**Mandatory**

The id token is a creator-specified value that is supposed to uniquely identify the addon, such that other addons are able to refer to it through the dependencies and incompatibles tokens.

The specified value must be a string. Only alphabetical and numerical characters are allowed, as well as the characters +, -, _ and -.

To ensure that this value is as unique as possible, try to use a prefix that is unique to you as an author, separated by a dash, then followed by an abbreviation of the title of the addon.

Example usage:

`"id": "db64-exampleaddon",`

### `version` - Addon Version
**Optional**

Takes a single string value which specifies the version of the addon. This value is used by dependencies to refer to a specific required version of an addon. If the string is omitted, the dependency will always match.

The version string must be a sequence of number segments separated by periods. The string may end with a dash, followed by an arbitrary ASCII character sequence. Dependencies will typically assume a running numbering system, i.e. =>1.4 is 1.4 or newer. Thus it's required that you stick to x.y version labels with optional text as -z at the end.

While this token is optional, it is still recommended to specify a version for each released addon package.

Example Usage:

`"version": "3.14-RC2",`
Other examples:
`{ "1.0",  "2.0.0.0",  "3.4-alpha", "0.1.20" }`

[#](https://lerppu.net/db64/game---Game-Dependency)game - Game Dependency
Optional token.

Takes either a string, or an array of strings as value. Specifies the type of game for which this addon can be used. For instance, if the specified gametype is "duke3d", the addon will not appear in the menu if Ion Fury is currently running.

If multiple strings are specified, the addon will show up for all of the specified games. If this token is omitted, the addon will show up for any game.

Recognized values are:

{ "any", "duke3d", "nam", "ww2gi", "fury" }
Example usage:

"game": ["nam", "ww2gi"],
[#](https://lerppu.net/db64/gamecrc---Extended-Game-Dependency)gamecrc - Extended Game Dependency
Optional token.

Takes either a hex string, an integer, or an array of hex strings or integers as value. Each value is the CRC32 checksum of the GRP that must be found in the dependency chain of the currently selected game package. Like the "game" token, this token restricts which game types the addon will show up for. If at least one CRC matches for at least one GRP in the dependency chain, the addon will appear in the menu.

This value can be used to achieve more fine-grained exclusion where the "game" token does not suffice. This is useful if the game dependency should be based on a custom grpinfo file, or if a specific version of a game is targetted, such as "World Tour" for Duke3D.

Example usage:

"gamecrc": "0x982AFE4A",
Or alternatively, as a signed integer:

"gamecrc": -1742012854,
It can also be an array of hex string or integer CRCs. If any is fulfilled, the addon will be shown:

"gamecrc": [ "0xdeadbeef", -1742012854 ],
[#](https://lerppu.net/db64/title---Addon-Title)title - Addon Title
Optional token, expects a string as value.

This is the name of the addon as displayed in the menu, and is used purely as visual information for the user. If omitted, the game will instead display the package or subfolder name. If the title exceeds the boundaries of the screen, it will be truncated.

Example Usage:

"title": "Duke Nukem 4D"
[#](https://lerppu.net/db64/author---Addon-Author)author - Addon Author
Optional token, expects a string.

Name of the author and/or possible contributors, which will be displayed in the info box on the menu. If omitted, will not display any authors.

If the string length exceeds the screen boundaries, the text will wrap. Therefore, you can specify as many authors as needed.

Example Usage:

"author": "Bob Bobbington and the musketeers"
[#](https://lerppu.net/db64/description---Addon-Description)description - Addon Description
Optional token.

Expects either a single string, or an object that contains the path to a description file. This defines the addon description shown to the user, which can include a brief of your addon, story, further credits, links and other bits. You can format the string using newline characters ("\n"), as well as color palette sequences (e.g. "^12" for palette 12).

If a filepath is specified, then this path should be relative to a subfolder contained within the package. There is no length limitation imposed currently. If omitted, will not display a description.

Example usage:

"description": "^2Example addon continues!\n\n^0Aliens are at it again and have created an example addon to cause further mayhem!\n\nStory and conception by Bob Bobbington and maps by The musketeers! (Dank Dave & Steve Jobs)"
Or, if referring to a separate file for better formatting:

"description": { "path": "path/to/desc.txt" }
[#](https://lerppu.net/db64/preview---Preview-Image)preview - Preview Image
Optional token.

Expects a string as value, which represents the relative path to an image file contained within the package. If the image is successfully imported, will display a preview while the addon is under the cursor in the menu. Accepts .PNG, .JPG, .GIF, .BMP and .PCX files.

Animations are not supported, and the dimensions of the image are restricted to 320x200px.

Example usage:

"preview": "path/to/preview.png"
[#](https://lerppu.net/db64/GRP---Additional-GRP/ZIP-packages)GRP - Additional GRP/ZIP packages
Optional token.

Accepts either a string or an array of strings as value. Defines a list of relative paths to GRP or ZIP archives contained within the package. These will be loaded together with the remaining addon content once the addon is activated.

Example usage:

"GRP": "path/to/package.grp"
or

"GRP": [ "package1.grp", "package2.zip" ]
[#](https://lerppu.net/db64/CON---CON-Script-Path)CON - CON Script Path
Optional token.

Accepts either a single object, or an array of objects as value. Within each object you specify the path to the CON script, as well as the type of the script. Paths must be relative from the addon package base folder.

There are currently two types of scripts:

"main": The specified CON script will be loaded as a replacement for "GAME.CON". In other words, this script acts as a total replacement for the game's CON files. Specifying one such script automatically designates your addon as a Total Conversion.
"module": The specified CON script will be appended to the existing scripts, and will be loaded together. This is useful, for instance, to load scripts that define new level, episode and music slots, or new actors, but which otherwise preserve the behavior of the base game.
Note that there is limited support for overriding existing CON definitions at this time. It is however possible to override level, music and episode definitions, for instance. More may be introduced later on in development.

Example usage:

"CON": { "type": "main", "path": "path/to/game.con"}
or as a module:

"CON":
[
  { "type": "module", "path": "path/to/moduleA.con"},
  { "type": "module", "path": "path/to/moduleB.con"}
]
[#](https://lerppu.net/db64/DEF---DEF-Script-Path)DEF - DEF Script Path
Optional token.

Accepts either a single object, or an array of objects as value. Used exactly like the "CON" script token, but instead loads DEF files. Paths must be relative from the addon package.

Also supports two types of scripts:

"main": The specified DEF script will be loaded as a replacement for "DUKE3D.DEF". In other words, this script acts as a total replacement for the game's main DEF file. Specifying one such script automatically designates your addon as a total conversion.
"module": The specified DEF script will be appended to the existing scripts, and will be loaded together. Allows overriding of existing DEF commands as well.
Example usage:

"DEF": { "type": "main", "path": "path/to/duke3d.def"}
or as a module:

"DEF":
[
  { "type": "module", "path": "path/to/moduleA.def"},
  { "type": "module", "path": "path/to/moduleB.def"}
]
[#](https://lerppu.net/db64/RTS---RTS-File-Path)RTS - RTS File Path
Optional token.

Expects a single string, which describes the relative path of the RTS wad file to load. RTS files contain the sounds used for the "Remote Ridicule" taunts, and are structured like WAD files from Doom.

Example usage:

"RTS": "path/to/game.rts"
[#](https://lerppu.net/db64/dependencies---Addon-Dependencies)dependencies - Addon Dependencies
Optional token.

Expects either a single object, or an array of objects as value. Each object contains at least the identity ("id") of the required addon, and optionally also a version dependency.

For example you can require an official addon as a base and then supply additional maps or art as an addon to it. This makes it possible to, for instance, create maps explicitly for "Duke Nukem: Life's a Beach" without needing to integrate the maps into the dependency itself.

Version dependencies accept the following strings as prefix ">=", "<=", "==", ">" or "<". If the prefix is omitted, exact equality is assumed. If the version is omitted, compatibility with all versions is assumed.

Note that version strings are compared per segment, until a difference in value is detected. Characters after the dash are compared using lexical order.

Example Usage:

"dependencies":
[
  {"id": "dukevaca" },
  {"id": "vacaplus", "version": ">=1.2.2" }
]
[#](https://lerppu.net/db64/incompatibles---Incompatible-Addons)incompatibles - Incompatible Addons
Optional token.

Expects either an object, or an array of objects. Uses the same format as dependencies, and prevents activating the selected addon with any of the ones listed within this token.

In case your mod is known to break or otherwise is incompatible with some known addons, you may list said incompatible addons using this token, to prevent users from launching them together.

Example Usage:

"incompatibles": {"id": "brutal-duke", "version": "<2.0" }
[#](https://lerppu.net/db64/rendmodes---Compatible-Renderers)rendmodes - Compatible Renderers
Optional token.

Expects either a single string, or an array of strings. Each string represents one supported renderer. If omitted, all modes are implicitly assumed to be supported.

If your mod requires a certain renderer to be used, then you can specify them using this token. For example, a HRP+Model pack should boot into polymost/polymer, and conversely, some maps may only look correct in classic mode.

If the user currently has an incompatible rendermode selected, the game will automatically switch to the lowest supported mode after reboot (e.g. if "Classic" is not supported, the game switches to the "Polymost" renderer if available).

Supported values are:

{ "classic", "polymost", "polymer", "opengl" }
OpenGL stands for either "polymost" or "polymer".

Example Usage:

"rendmodes": [ "classic", "polymost" ]
[#](https://lerppu.net/db64/startmap---Map-File-to-Launch-after-Reboot)startmap - Map File to Launch after Reboot
Optional token.

Expects a single object, which either specifies the relative path to a map file as a string, or integers pointing to a specific map slot. Can load both usermaps as well as levels defined in a specific episode slot.

The "volume" token is the "episode" slot, while the "level" token is the level slot.

Allows you to auto-start a map after the addon was activated and the game has rebooted. The player will be displayed the skill select menu before the level is started. The player is able to abort starting the level as well, which will return him back to the main menu.

Example Usage:

Usermap:

"startmap": { "file": "path/to/file.map" },
Level Slot:

"startmap": { "volume": 0, "level": 3 }