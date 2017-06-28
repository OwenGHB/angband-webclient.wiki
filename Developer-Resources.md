## Introduction
This page contains information helpful to those who are working on or wish to work on Angband-Live.

Angband-Live connects users to actual running game processes directly through the web browser. It allows the user to interact with GCU based games like Angband and its variants using their keyboard with an experience almost identical to playing on their local machine through a terminal emulator. Almost identical because modern browsers reserve certain key combinations (such as CTRL+T) and it is not possible for Javascript to intercept them. For more information on that see [this stack overflow answer](https://stackoverflow.com/a/7296303). User data is preserved on the server for authenticated users which enables them to continue play right from where they left off on most computers with internet access.

## Basic System Architecture
**TODO**

## Supported Games
* [Angband](http://rephial.org/) (of course)
* [PosChengband](https://sites.google.com/site/poschengband/)
* [FAangband](http://angband.oook.cz/faangband/)
* [Sil](http://www.amirrorclear.net/flowers/game/sil/)

## Game Data File System Map
Each game stores two types of data on the file system. The first type is static data that ships with the game and is the same for all users. This data only changes when there is an update to the game. The second type of data, user data, is specific to each user account and game. Each player is granted a user directory, though players are generally unaware of this. In that directory all character dumps, screenshots, preferences, keymaps and other such files are stored. The game and its variants make a distinction between a 'user' directory and 'var' directories for storing save and scorefiles. The rationale is limiting read/write access to score and savefiles by users, and this is respected by the server - saved games cannot be downloaded for offline play, preventing 'savescumming'. The following list describes only the user data and where it is stored for each game.

## Introduction
This page contains information helpful to those who are working on or wish to work on Angband-Live.

Angband-Live connects users to actual running game processes directly through the web browser. It allows the user to interact with GCU based games like Angband and its variants using their keyboard with an experience almost identical to playing on their local machine through a terminal emulator. Almost identical because modern browsers reserve certain key combinations (such as CTRL+T) and it is not possible for Javascript to intercept them. For more information on that see [this stack overflow answer](https://stackoverflow.com/a/7296303). User data is preserved on the server for authenticated users which enables them to continue play right from where they left off on most computers with internet access.

## Basic System Architecture
**TODO**

## Supported Games
* [Angband](http://rephial.org/) (of course)
* [PosChengband](https://sites.google.com/site/poschengband/)
* [FAangband](http://angband.oook.cz/faangband/)
* [Sil](http://www.amirrorclear.net/flowers/game/sil/)

## Game Data File System Map
Each game stores two types of data on the file system. The first type is static data that ships with the game and is the same for all users. This data only changes when there is an update to the game. The second type of data, user data, is specific to each user account and game. Each player is granted a user directory, though players are generally unaware of this. In that directory all game save files, preferences, keymaps and other such files are stored. Players are permitted one set of user data files per game. That is, the user will have only one save file for Angband, one save file for PosChengband and so on. The same applies to any user settings files created by the in game menus. The following list focuses mostly on the user data and where it is stored for each game on the Angband-Live server. Please note that all caps identifiers like $USER is a placeholder, not actually part of the path.

### Common
The information in this section is the same or almost the same for all of the supported games.

All game binaries are stored in `/game`, so you'll find the Angband binary under `/game/angband` for example. nearly all the game libraries are stored in `/etc/game/$SUBDIRS` where $SUBDIRS may vary from game to game.

*TODO*: Screens/file directory stored in `/share` needs clarification

scarefiles and savefiles go in /var/games/game

and of course dumps and prefs go in the user's own directory
there's some inconsistency between variants about naming the subdirectories for each of these though
in versions older than 4.0 and variants which forked from them, default pref files are in lib/pref and data files in lib/edit
and the scores directory is called apex
since 4.0 pref files are in lib/customize and data files are in lib/gamedata
and the scores directory is named scores rather than apex
then a handful of variants also have a /bones directory for player ghosts

### Angband

### PosChengband

### FAangband

### Sil
