# **IT Project - Platformer made in Unity**

## Authors: Darren Regan, Darren Hallinan

## Mentor: Damien Costello

## Introduction
The following repository contains a Unity based 2D Platformer for a third-year project module Professional Practice in IT.

## Project Overview
The purpose of this project is to create a 2D platformer in unity.

## Idea's for Implementation
### Theme
* Main character based in a forest/jungle theme area or a generic castle which wood themed assets. [Example of a basic forest/jungle theme](https://youtu.be/ViKMkgr9mag?t=2m39s) | [2nd Example](https://corona-cdn.coronalabs.com/mp2/u10258/product-media/screenshots/pic5abfa4c2e7faf9_-x350_41090195.jpeg)

### Enemies
* **Potential Bosses:** Different types of Large Birds, Wyvern, Dragon, Pterodactyl etc
* **Boss** [Dragon] Legendary mythical creature with four legs and two wings that can shoot fire at the player
* **Common Enemies:** Small birds, Spiders, Wasps, Monkeys, Frogs
* **Enemies Abilities:** Shoot projectiles (Fruit, Eggs, Nuts, Bee stingers)
* **Enemies Drops:** Drop a currency for player upgrades
* **Enemies AI** A * Pathfinding https://arongranberg.com/astar/docs/


### Player
* **Main Character:** A [Cassowary](https://www.google.com/search?q=cassowary&rlz=1C1CHBF_enIE829IE829&source=lnms&tbm=isch&sa=X&ved=0ahUKEwiD_amV68zgAhWrSxUIHcqTBp0Q_AUIDigB&biw=1745&bih=881)
* **Character Movements:** Double jump, access to movement while in air/jumping, dashing, slide/jump off walls
* **Character Abilities:** Shoot Projectiles(Gun, bow, Fruit/Nuts/Eggs) / Melee Attacks
* **Upgrades:** Double/triple Jump, increase HP/DMG/Move speed modifiers
* **Upgrades:** Different projectile weapons e.g (Shoot +2 projectiles) (+ inc proj speed) (-dec projspeed + inc proj damage)

### Level Design
* **Puzzles:** Semi-Challenging puzzles with different styles such as [I Wanna Be The Boshy](https://www.youtube.com/watch?v=tsCCW_N1JEw), [Switch](https://youtu.be/u4gZ4_UN6tU?t=6m57s), [Super Meat Boy](https://youtu.be/A3utfyTca5Y?t=1m57s), [Super Metroid](https://youtu.be/UJPrUcYibL4?t=6m27s)
* Multiple Levels instead of a single long level
* Platforms can be Trees + Vines
* Level design could be easy platform area > medium/hard platform area > boss fight
* Player currency in hard to reach area's e.g (Multiple wall jumps to reach etc)
* Parralaxing with a darkground and lighting to add additional depth to levels
* Static Levels and maybe generated rooms with tiling if we have time to complete it
* Game should be hard but not impossible to the point where its not fun.

### Sprites
* Create our own sprites using [Unity](https://docs.unity3d.com/Manual/SpriteCreator.html) and [Photoshop](https://design.tutsplus.com/tutorials/how-to-create-an-animated-pixel-art-sprite-in-adobe-photoshop--cms-20428)
* Use free available sprites if needed [Example](https://assetstore.unity.com/packages/2d/textures-materials/2d-jungle-collection-free-120657)
* **Sprites to create:** Player, Enemies, Final Boss Background + Foreground, Tile-sets for puzzles
* **Main Character:** Main Sprite should be a Cassowary, with a fairly large body with a recognizable head.
* Animate Sprites in Unity using the animator + animation tool.
* Animate Idle + Walk/Run + Jump with a animationController + playerIdle, playerWalk, playerJump animations

## Playable Character (PC) Sprites
* This is the only one set of sprites created from scratch for this project
* Making a custom sprite sheet ended up taking up a lot of time so some shortcuts had to be taken to get the coding done
* Had to create a walk/run, idle, and jump animation. Due to a lack of software, this was all done by hand in Adobe CS6

## A * Pathfinding
* https://www.arongranberg.com/astar/docs/getstarted.php
* Is a computer algorithm that is widely used in pathfinding and graph traversal
* Uses a graph with user determined nodes to find closest path to target
* Used due to good performance and accuarcy
* Was developed in 1968 to combine heuristic approaches like Greedy Best-First-Search and formal approaches like Dijsktra’s Algorithm
* Using a combination of both A* can guarantee the shortest path to the target

**Example of how the algorithm will determine the most efficient path to the target**

![Example GIF of pathfinding](https://upload.wikimedia.org/wikipedia/commons/5/5d/Astar_progress_animation.gif)

**Another example of paths but each node traveled is given a value**

![Pathfinding Algorithm](https://koenig-media.raywenderlich.com/uploads/2011/09/Cat-Maze_G.jpg)

### Difference between a Greedy Best-First-Search and A *

**Greedy Search**

![Greedy Search](http://theory.stanford.edu/~amitp/game-programming/a-star/best-first-search-trap.png)

* Greedy Search here does less work but its path is clearly not as good as A * Pathfinding

**A Pathfinding**

![A * ](http://theory.stanford.edu/~amitp/game-programming/a-star/dijkstra-trap.png)

* Here you can see the path from A* is much better then the Greedy Search

## TextMesh Pro
* Used to create the text for the main menu
* Has a lot more options in terms of styling and fonts over the standard Unity text editor

## Player + Enemy UI
* Use Unity's UI options to create an image that I made into a health bar
* Following that, you can attach the image to a canvas and apply settings such as scale with canvas using a Rect Transform Option
* Similar to the health bar, I create a text element and attach it to the canvas for scaling
* Create a script called Status to control the canvas when enemy or player is hit
* Edit enemy script to allow changes to current and max hp. Using Mathf.Clamp to with values 0, to maxHealth to prevent negative numbers for HP
* Added more options to edit health in enemy script
* Added HP bar to enemies that decreases in size when hit
* Added a Header for HP Bar decrease to make it optional as some enemies won't need hp bars to decrease due to some being one-shot
* Added three hearts to the top left of the screen to represent the player's health
* Added script to change the sprite of the hearts when damage is taken or health is regained

## Developing the Boss
* Read up on and watched online tutorials to get an understanding of how boss battles are programmed
* Found a ready-made sprite sheet for the dragon, linked down below in references
* Used a classic game feature of having the boss go through three stages before being defeated
* Made a controller with three different phases to represent these stages
* All actions in each phase and the stage intro phases themselves needed their own coding along with animations
* Added a big HP bar to the bottom of the screen that is linked to the boss' HP
 
## Development Process

### Sprint 1
* Learn basics of Unity by making a simple platformer with free unity development packs
* Learn how to apply physics to different objects
* Learn how to code player movement, apply gravity, movement while jumping etc
* Learn how to introduce projectile weapons (gun, bow, etc)
* Add moving objects that will kill player when touched 
* Look into Parralaxing, lighting and Tiling
* Add GameMaster for stuff like HP/DMG etc

### Sprint 2
* Finish first level of game
* Add Enemies with A.I etc
* Complete sprites
* Animated Main Character with Idle, walk/run and Jump

### Sprint 3
* Add Upgrade Stats + weapons
* Add Boss Room
* Add additional features

## Conclusions - Darren Regan
* Underestimated the amount of time needed to polish a simple game
* Understanding the importance of Art Assets, it was very difficult to find any good art assets so i ended up using generic or default assets
* I achieved my goal which was to learn Unity
*

## Conclusions - Darren Hallinan
*
*
*
*

## References
* [A* Pathfinding Starting Tutorial](https://www.arongranberg.com/astar/docs/getstarted.php)
* [TextMash Pro Manual](https://docs.unity3d.com/Packages/com.unity.textmeshpro@1.3/manual/index.html)
* [Boss Dragon Sprites](https://free-game-assets.itch.io/dragon-2d-game-character-sprite-sheet)