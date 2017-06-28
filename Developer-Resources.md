## Introduction
This page contains information helpful to those who are working on or wish to work on Angband-Live.

Angband-Live connects users to actual running game processes directly through the web browser. It allows the user to interact with GCU based games like Angband and its variants using their keyboard with an experience almost identical to playing on their local machine through a terminal emulator. Due to browser limitations, there are some restrictions due to key combinations reserved by the browser. For more information on that see [this stack overflow answer](https://stackoverflow.com/a/7296303). User data is preserved on the server for authenticated users which enables them to continue play right from where they left off on most computers with internet access.

## Basic System Architecture
**TODO**

## Supported Games
* [Angband](http://rephial.org/) (of course)
* [PosChengband](https://sites.google.com/site/poschengband/)
* [FAangband](http://angband.oook.cz/faangband/)
* [Sil](http://www.amirrorclear.net/flowers/game/sil/)

## Game Data File System Map
Each game stores two types of data on the file system. The first type is static data that ships with the game and is the same for all users. This data only changes when there is an update to the game. 
