# Table of Contents
    
- [The Hitchhikers Guide To ElmoRim](#the-hitchikers-guide-to-elmorim)
    - [Gameplay](#gameplay)
    - [MCM Customization](#optional-mcm-customization)
    - [What I Wish I Knew When I First Played ElmoRIM](#what-i-wish-i-knew-when-i-first-played-elmorim)
- [Tweaking the Game Settings](#tweaking-the-game-settings)
    - [BethINI](#bethini)
    - [LOD](#LOD)
    - [ENB Settings](#enb-settings)
- [Development](#development)
    - [Known issues](#known-issues)
    - [Roadmap](#roadmap)


# The Hitchikers Guide To ElmoRim

## Gameplay

ElmoRim is centered around vanilla content. As such, anyone familiar with Skyrim should be able to jump right in and start playing after reading about the mods listed below. **Users are expected to read this section and visit each mods nexus page.**

 ### ElmoRim Control scheme:
  - The ElmoRim keyboard control scheme might seem a bit unorthodox at a glance. It is inspired by the excellent [Streamlined Skyrim](https://github.com/TerribleBrad/Streamlined-Skyrim/blob/main/README.md) modlist and offers a compact layout. While it certainly can be modified, it is recommended that users give it a try. Much thought has gone into tweaking the controls to allow quick and easy access to all necessary actions.  

  - ElmoRim features mods that support playing with a controller. However, no pre-configured control scheme is provided and users are encouraged to create their own setup.
  
  ![](https://user-images.githubusercontent.com/118224262/203798608-b3ff4000-b3e0-422e-8159-1afaa94cee59.jpg) 
  
  ![](https://user-images.githubusercontent.com/118224262/203798474-0566bb92-4e11-4baf-9176-074f33738566.png).

  >Mouse button layout may differ between systems and need to be reconfigured. This can be done in game for all actions except power attack which is configured in OneClickPowerAttack.ini in the mod One Click Power Attack. Change *ForceRightKey* to the appropriate key. DX scan codes can be found [here](https://www.creationkit.com/index.php?title=Input_Script#DXScanCodes). 

  ### Elden Equip:
 The combat in ElmoRim is a lot more fast paced than vanilla Skyrim. This means a new system for smoothly switching between sets of weapons/spells/powers on the fly is needed. Elden Equip Does just that by providing a system inspired by Elden Ring where the left and right hand can be cycled independently. The same goes for items and powers.

 >Read the modpage carefully and experiment in game. It takes a while to get used to this way of equipping, but it offers a smoothness and flexibility far superior to vanilla. 

  ### ElmoRim Combat:
Offering an updated and immersive take on vanilla content is what ElmoRim is all about. The key to making it a truly enjoyable experience is pairing all that Skyrim has to offer with the fast paced, responsive and impactful combat of modern action games.  
ElmoRim comes with all the bells and whistles in this department. 
* [Attack - MCO|DXP](https://www.skyrim-guild.com/mods/attack) creates a smooth flow by adding movement to all attack animations. 
* [Precision](https://www.nexusmods.com/skyrimspecialedition/mods/72347) provides a sense of impact by fixing hitboxes, adding weapon trails and implementing hitstop animations.
* [Valhalla Combat](https://www.nexusmods.com/skyrimspecialedition/mods/64741) overhauls Stamina management to encourage a high paced playstyle. It also features an unparallelled timed block function and and a Stun/Execute system.  
* [One Click Power Attack](https://www.nexusmods.com/skyrimspecialedition/mods/60878) introduces a separate key for performing power attacks, giving the player control over what happens and when. Default key: `MB4`
* [SCAR - Skyrim Combos AI Revolution](https://www.nexusmods.com/skyrimspecialedition/mods/72014) makes enemies use attacks in the same way that MCO does for the player.
* [TK Dodge RE](https://www.nexusmods.com/skyrimspecialedition/mods/56956) adds dodging. Default key: `Spacebar`
* [Poise - Stagger Overhaul](https://www.nexusmods.com/skyrimspecialedition/mods/72653) and [Poisebreaker](https://www.nexusmods.com/skyrimspecialedition/mods/74032) make combat more tactical by causing actors to stagger when hit. This creates many interesting scenarios where the player can seize the advantage and go HAM on a staggered opponent, but risk getting staggered and overwhelmed by nearby enemies.
### Skyrim Unbound
ElmoRim uses [Skyrim Unbound](https://www.nexusmods.com/skyrimspecialedition/mods/27962) as the alternate start mod.
* In order to start chargen hit *Enter* after loading in. If the player character seems to be frozen during RaceMenu, just swap race or gender and swap back, it should unfreeze them. This is an issue with DAR Cacheing.
* Once finished with chargen, open up the *Skyrim Unbound* MCM menu and customize Standing Stone, whether or not the player is a vampire/werewolf, equipment, spells and starting location.
  - It is possible to choose whether or not the player is the Dragonborn and, if they are not, whether or not they are able to use shouts.
* Once finished, hit Enter again and choose *Continue*.

### ElmoRim Lite Needs:
Elmorim comes with a unique setup for survival elements, seamlessly integrated into the general gameplay. 

#### Sleep
The mod [Incremental Injuries](https://www.nexusmods.com/skyrimspecialedition/mods/55114) introduces the need to sleep organically by reducing max Magicka/Health/Stamina as they are spent. They are restored by sleeping 6+ hours in-game. 

  >By default, ElmoRim also uses the mods [Incremental Gains](https://www.nexusmods.com/skyrimspecialedition/mods/67270) & [Hardcore Level Up - Incremental Gains Addon](https://www.nexusmods.com/skyrimspecialedition/mods/72741) which increase max Magicka/Health/Stamina by a small amount each time the player sleeps. The attributes increase proportionally to how much they were reduced before sleeping. 
  >
  >This replaces the vanilla attribute progression. Selecting an attribute upon levelling up will now only increase that attribute by one point.
  >
  >These two mods can be disabled if the vanilla system is preferred.

#### Eat/Drink
[Apothecary - Food and Drink Addon](https://www.nexusmods.com/skyrimspecialedition/mods/52130) alters food and drink to make them give long lasting passive regeneration buffs. The buffs are very well balanced and incentivize eating and drinking regularly without making the buffs OP.   

#### Cold
The cold system from [Sunhelm - Survival and Needs](https://www.nexusmods.com/skyrimspecialedition/mods/39414) is used to reward preparation and increase immersion. Other Sunhelm mechanics are disabled.

#### Camping 
[Camping Lite](https://www.nexusmods.com/skyrimspecialedition/mods/2370) is a lightweight mod that provides an option for pitching a tent & lighting a fire for warmth/cooking. 

#### Carry Weight 

ElmoRim limits the player to 150 points of carry capacity. The only way to increase this limit is through perks, gear or crafting a [Simple Leather Backpack](https://www.nexusmods.com/skyrimspecialedition/mods/42455). Be wary though, while backpacks help fit that final piece of sliced cheese into the players inventory, they also come with a [Backpack Penalty](https://www.nexusmods.com/skyrimspecialedition/mods/57206). This penalty heavily reduces stamina regeneration in combat. *In essence, backpacks are meant to carry loot out of dungeons - not into them.*

### Experience:
[Experience](https://www.nexusmods.com/skyrimspecialedition/mods/17751) changes how levelling works in Skyrim. Instead of player level being tied to skill level, experience is now earned through completing quests, discovering new locations and killing enemies.

### Simplest Horses:
The best mod for horse management in Skyrim. [Simplest Horses](https://www.nexusmods.com/skyrimspecialedition/mods/54225) gives the player the ability to have the horse follow,wait and stash items with a single button. If the crosshair is aimed at the horse, pressing the button opens the horses inventory. Otherwise it triggers the horse whistle, telling the horse to wait/follow.
## Optional MCM Customization

#### Skyrim Unbound  
Dragons are set to appear after 7 to 21 days by default. They will appear at word walls before appearing in the wild. They can be configured to spawn faster/slower/instantly or spawn based on level instead.
 
#### Better Third Person Selection
Enable/disable the filters that prevent the player from accidentally stealing items when trying to interact with the world.
 
#### Favourite Howls Menu  
Customize which powers will be in the favorites menu (for werewolves).
 
#### Improved Alternate Conversation Camera
Tweak the dialogue camera. Notable settings include *Switch Target* (for Witcher-Style Dialogue Camera), *Force Third/First Person* and *Camera Offsets*.
 
#### Optimal Potion Hotkey
Customize *Health potion hotkey* (Default: `H`). Add a hotkey for stamina/magicka potions.

#### Simplest Horses
Customize *Horse Control hotkey*(Default: `V`).
  
#### SmoothCam
By default the list uses [Adventurer's Preset](https://www.nexusmods.com/skyrimspecialedition/mods/59997). Feel free to download and install other presets.

#### Survival Control Panel
Enable/disable *Sleep to level up*.   

#### True Directional Movement  
Customize *Target Lock* keybind here (Default `MB4`).

#### Valhalla Combat
The core of the combat balance in the list. 
  * Stamina: The settings here have been configured for what has been determined to be the most balanced gameplay. Feel free to tweak them. 
  * Timed Block: Enable or disable the *Tackle* mechanic (Default: `Disabled`).
  
  * Compatibility: Choose whether or not to use animations from [Poise](https://www.nexusmods.com/skyrimspecialedition/mods/72653).
      - *Special Meter Control* should say `Not Obtained`. The special meter is reserved for displaying poise values.

## What I Wish I Knew When I First Played ElmoRim
***GET OP EARLY ESSENTIAL BEGINNERS TIPS ONE SHOT GUIDE***

In all seriousness, ElmoRim plays pretty close to vanilla and this wiki accounts for any notable differences. However it always helps to have a plan when starting a new playthrough.

 1. Craft a Camping Kit ASAP
* 2 x Wolf Pelt
* 1 x Iron Ingot
* 6 x Leather
* 6 x Leather Strips
* Craft at any forge

2. The manual for crafting Backpacks can be found outside the Drunken Huntsman in Whiterun

3. Bring a Woodcutter's Axe

4. Bring gear suitable for cold weather

5. Don't loot everything in sight - carry weight is limited

6. Quick Light is useful - use it

7. If the enemies healthbar is flashing and a metallic sound plays, they can be executed. `Default key: MB3`

# Tweaking the Game Settings

## BethINI

To get some more FPS, tweak the following values in the detail section in BethINI.

- `Visuals>Grass Density`: Change to 60 (or 20 for more dense grass)
- `Detail>Remove Shadows`: Enable (This is not recommended, but can help as a last resort)

By default TAA is disabled as per Patrician ENBs recommendations. Antialiasing in Skyrim has always been a bit, difficult. As such, it comes down to a trade off between higher sharpness/noise and more blur/smoothness. Users are encouraged to experiment and decide which is preferred.

- `Basic>Antialiasing`: Enable TAA

The best AA in Skyrim is higher resolution. If the game runs smoothly at 1080p@60FPS, increasing the resolution is an option. Here, it comes down to a trade off between visual quality and dropping 10-20 FPS depending on where the player is in-game.

- `Basic>Resolution`: Change to 2560x1440

## LOD
By default, ElmoRim ships with an LOD based on the *Low* settings profile in DynDOLOD. This is a massive improvement over vanilla LOD, both in terms of visual consistency as well as quality. Still, users with enough headroom in terms of FPS can [generate](https://www.youtube.com/watch?v=encZYHEeQrQ) new LODs with higher quality, 3D tree models and even distant grass. ElmoRim has a grass cache already setup to this end.

## Grass
To generate grass LOD, follow these [instructions](https://dyndolod.info/Help/Grass-LOD). This is only recommended for users with FPS to spare.

To increase performance, disable No Grass In Objects and *ElmoRim - Grass Cache*.

## ENB Settings
If you want to tweak your ENB to improve performance, consider looking at Annakin's [ENB Tips](https://github.com/The-Animonculory/Modding-Resources/blob/main/ENB%20Tips.md) guide. 

To quote her, here is a short answer to improve performance with an ENB turned on.
> - Uncheck `EnableLens`.
> - Uncheck `EnableBloom`.
> - Uncheck `EnableDepthofField`.
> - Uncheck `EnableTessellation` in `WATER`.
> - Uncheck `ComplexFireLights` and `ComplexFireLights`   
>OR  
>   - Uncheck `EnableBigRange` under each of these two settings.

To open the editor, press *F11* in-game.


# Development
## Known Issues
Everything is tracked using the GitHub [Issue Tracker](https://github.com/ElmoDFGD/ElmoRim/issues). Check this page before reporting any suspected bugs. If the issue in question isn't listed, feel free to register a new one.

## Roadmap
ElmoRim development going forward will almost exclusively be about fixing bugs and improving what is already there. The attentative reader will probably have noticed my aversion to new content. The reason for this is simple: Creating an engaging storyline and backing it up with solid voice acting is HARD. These things are professions for a reason.

For all my years of modding Skyrim I have only found three mods that deliver a solid narrative and don't give me the heebe-jeebies when listening to their voice acting. 

* [Legacy of the Dragonborn](https://www.nexusmods.com/skyrimspecialedition/mods/11802)
* [Inigo](https://www.nexusmods.com/skyrimspecialedition/mods/1461)
* [The Forgotten City](https://www.nexusmods.com/skyrimspecialedition/mods/1179)

So IF new content is added to ElmoRim, it will be these mods.

Anyway, here are the current plans for ElmoRim:

### Now
* Bug fixes
* Difficulty balancing

### Later
* Tweak animations
* Visuals and performance

### Someday, maybe
* Add non-heebe-jeebie-content