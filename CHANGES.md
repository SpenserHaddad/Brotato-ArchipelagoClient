# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.18.2] - 2026-12-18

### Changed

- Undo the fix in 0.18.1. This was caused by a change in Brotato that devs reverted after I mentioned it (neat!)

### Fixed

- Fix an issue where saving and quitting a run, then starting a new run without going to the main
  menu, caused the mod to think that any subsequent runs were being played as the character from
  the first run, and not sending checks for the correct locations as a result.

## [0.18.1] - 2026-11-08

### Fixed

- Fix game crashing when loading parts of the mod before Brotato was fully initialized.

## [0.18.0] - 2026-11-02

### Added

- Added options for including the characters from the Primal Dread DLC:
  - `enable_primal_dread_dlc` to enable/disable DLC settings (more may come in the future).
  - `include_primal_dread_characters` to select the DLC characters to include in generation.
- Added new Primal Dread values to the `starting_characters` option.

### Changed

- Set the Archipelago Client version of the mod to 0.6.8.
- Updated the minimum supported Brotato version for the mod to 1.2.0.0 (the Primal Dread update)

### Fixed

- Fix mod breaking on the 1.2.0.0 update due to changes in DLC detection.

## [0.17.2] - 2026-10-26

### Changed

- Enabling more logging for character unlock events.

## [0.17.1] - 2026-10-14

### Changed

- The "Run Lost" screen now shows a custom message and icon when killed by Deathlink.

### Fixed

- Fix Deathlink not being processed due to internal changes in Brotato
- Fix the mod giving the player all received AP items when replaying the Wave 1 due to 
  [Hourglass.](https://brotato.wiki.spellsandguns.com/Hourglass)

## [0.17.0] - 2026-10-13

### Added

- New option: `include_elites_in_logic`
  - When set, considers elites when determining access logic. Assumes you are playing
    on Danger 2 or higher.
  - Currently only affects legendary loot crate pickup logic (see below).

### Fixed

- Fix `num_wave_caps` options not being mapped to the actual value when generating.
- Logic for legendary loot crate pickups now requires that at least one character is
  able to reach a wave where they can drop:
  - Wave 11 if `include_elites_in_logic` is 1.
  - Wave 20 otherwise.

## [0.16.0] - 2026-09-17

### Added
- New Feature: Progressive Wave Caps
  - The game now has a cap on the highest wave that can be played from the start.
  - A set of new items, "Progressive Wave Cap (<character>)", has been added which,
    when received, increases the maximum playable wave for each character.
  - The logic for Wave Completed and Run Won locations now requires that the wave cap be
    greater than the wave number or 20, respectively.
  - Controlled by a new option, `wave_caps`, which sets the number Progressive Wave Cap
    Increase items for each character and the increase given by each one.
  - There are predefined values for `wave_caps`:
    - `one`: One wave cap, all 20 waves are reachable from the start
      (matches previous apworld behavior).\
    - `two`: Waves 1-10 are playable from the start, waves 11-20 require a cap increase.
    - `four`: Waves 1-5 are playable from the start, 6-10 require a single increase,
      11-15 require two, 16-20 require three.
    - `ten`: Waves 1-2 are playable from the start, 3-4 require one increase, etc.
    - `twenty`: Every wave past wave 1 requires a cap increase.
- Added Universal Tracker hooks to the apworld so it now uses the same characters as the 
  actual slot.

### Changed

- Reduced the maximum values of some options that were unfun at larger values:
  - `num_victories` is now 25 instead of matching the total number of characters.
  - `num_common_crate_drops` is now 25 instead of 50.
  - `num_legendary_crate_drops` is now 10 instead of 50.
- The amount of wins to unlock each group of loot crate checks has been adjusted so the
  thresholds are evenly distributed over the number of wins needed to goal.
  - Before, the last group could be unlocked much earlier in logic if the number of
    groups did not evenly divide into the number of wins needed.


## [0.15.2] - 2026-08-14

### Fixed

- Fixed the client failing to connect if the player's name had non-ASCII characters.

## [0.15.1] - 2026-07-26

### Changed

- Incrased WebSocket buffer sizes in client mod from 20 MB to 80 MB.
  - This should (hopefully) be a bandaid fix until the new WS implementation is ready.

## [0.15.0] - 2026-05-12

### Added

- Added Wounded character from All Pain No Gain update (Brotato 1.1.15.0).


## [0.14.1] - 2026-04-28

### Added

- The "Connect" menu has been renamed to the "AP" menu and additional information has
  been added to it.
  - The Progress panel previously shown on the character select screen has been moved
    here.
- A new Slot Data panel now shows the slot data when connected.
- A new Options panel has been added for mod-specific configuration.
- Deathlink can now be set from the Options page to one of three modes:
  - Use the value set in the slot data/player options.
  - Force Deathlink on.
  - Force Deathlink off.
- Added a section to the Options panel to help with bug reporting:
  - Instructions on the best way to report feedback (in the Archipelago Discord).
  - A button to open the log file's location.
    - This is especially relevant now that Brotato has cross-platform builds.
  - A button to open the Brotato game development channel on the Archipelago Discord.

### Changed

- Disable the address, olayer, and password edit boxes in the connect UI when
  connecting/connected to an AP server.

### Fixed

- Fixed the main menu not initializing properly when the Archipelago mod was enabled.
- Fixed the character select screen constantly changing size when mousing over
  characters.
  - Unfortunately, the fix for this was to remove the Progress panel from the UI. The
    base game's UI is wider now due to the animated character portraits, and there's not
    enough horizontal space for the AP data. I may add this back in at some point if I
    think of a better way to handle it.


## [0.14.0] - 2026-02-16

### Added

- UI elements now use [Godot
  translations](https://docs.godotengine.org/en/3.6/tutorials/assets_pipeline/importing_translations.html#doc-importing-translations)
  for their text, enabling internationalization and conforming to modding best
  practices.

### Fixed

- Fix mod failing to load at game startup due to missing translation file.

## [0.13.0] - 2026-02-11

### Fixed

- Updated client mod to use new keys/ID-based reference system used by the game starting
  with the Paws & Claws update.

### Added

- Added new base game character, Beast Master, introduced in Paws & Claws update.

## [0.12.1] - 2025-12-08

### Fixed

- Fixed the game disconnecting when DeathLink is enabled upon receiving non-DeathLink
  Bounced commands (which appeared as the game disconnecting after a short time).
- Fixed DeathLink adding the room's tags to the player slot.
- Fixed template YAML requiring unreleased AP version.

## [0.12.0] - 2025-11-12

### Added

- Added DeathLink support to the apworld and client mod.
  - Must be enabled via the new option in the YAML.
  - Once DeathLink is enabled, it cannot be turned off. A future update will add the
    ability to toggle DeathLink within the game itself.

### Fixed

- Several internal fixes to account for changes in consumable metadata and other
  miscellaneous changes.

## [0.11.1] - 2025-10-27

### Fixed

- Updated game internals to support Brotato 1.1.13.0 (the "New Dawn" update)

## [0.11.0] - 2025-10-25

### Added

- The character selection menu now only shows characters which are included in the
  player's slot.
- Locked characters now use their character portrait instead of the "padlock" icon to
  make it easier to see which characters are available.
  - The portraits are still faded to indicate they are not selectable yet.
- The locked panel now displays the text "Missing AP item for <character name>" instead
  of the base game requirement to unlock the character.
- When connecting to an Archipelago server, various information is now logged to help
  with debugging.
  - The information is logged to the Brotato mod log file at
    `%APPDATA%/Brotato/logs/modloader.log`.
- Add the `archipelago.json` manifest file format as will be required by Archipelago
  0.7.0.

### Changed

- The `brotato.apworld` file is now created using the ["Build APWorlds Launcher
  Component"](https://github.com/ArchipelagoMW/Archipelago/blob/main/docs/apworld%20specification.md#build-apworlds-launcher-component)
  as will be required by Archipelago 0.7.0.
    - The apworld has no functional changes from the previous release, and still is
      compatible with Archipelago 0.6.3.


## [0.10.1] - 2025-09-01

### Fixed

- Fixed checks no longer being sent in a run if a failed wave is retried.
- Fixed error when resuming a saved run from the main menu.

## [0.10.0] - 2025-08-06

### Fixed

- Further increased WebSocket buffer size to account for very large saved runs.
- Fixed dying on Wave 20 counting as a won run.

### Changed

- Saved runs are now compressed using [Zstandard](https://facebook.github.io/zstd/)
  before being sent to the Archipelago data storage to reduce data size.
  - Uncompressed runs are still supported, and are automatically compressed when 
    re-saved.

## [0.9.1] - 2025-07-17

### Fixed

- Fix game disconnecting from the MultiServer if there is a saved run bigger than the
  mod's inbound buffer.
- Fix game error if a player has more Brotato Items than were selected in the options.
  - This should only occur if someone uses the server console to give a player extra
    items.

### Changed

- The game will now attempt to connect with WSS first instead of WS, which should speed
  up connecting to archipelago.gg.
- Update client version to 0.6.2 when connecting.

## [0.9.0] - 2025-07-11

### Fixed

- Fixed plando being able to place items in the "Run Won" locations.

### Added

- Added support for saving in-progress runs.
  - Whenever the base game would save, the current run is also saved to the multiworld
    server.
  - A separate save is kept for every character.
  - **Co-op saving is currently not supported.**
  - When selecting a character with a saved run, the mod will ask if you want to resume
    from the last saved run or start a new run.
  - When connected to a multiworld, the "Resume" button on the main menu will take you
    to the last run played for that slot.
  - Saved runs are not deleted when you lose them, so you can retry a run with more AP
    items.
- Added the ability to skip to a particular wave.
  - The mod now tracks how the latest wave reached with each character.
  - There is now a button in the shop below the "Go" button that allows you to choose
    which wave to go to next.
  - You can only skip to waves that you have reached with that character previously.
  - The intent is to skip tedious "dead levels" when you have enough items to
    effortlessly beat earlier waves.
  - In co-op, you can skip up to the highest wave completed by all characters.


### Changed
- The game does not save any data itself (including progress, challenges, and runs)
  while connected to an AP server.

## [0.8.2] - 2025-06-19

### Fixed

- Fix inability to finish wave due to internal changes in Brotato 1.1.11.0 update.
- Fix Archipelago button in main menu having transparent background.

## [0.8.1] - 2025-04-26

### Added

- Common AP pickups now heal for 3 HP, and legendary pickups now heal for 100 HP, just
  like vanilla common and legendary loot crates.
- Add more detailed logging to the mod initialization to try and identify what causes
  the mod to fail to load on startup occasionally.

## [0.8.0] - 2025-04-07

### Fixed
- World generation should now be generally more reliable, with less fill errors.
- The method used to calculate the wave value used to generate each Brotato item given
  has been updated to properly distribute the values over waves 1-20. Before, it would
  bias towards lower values, and possibly not give any of higher waves if there were not
  enough items.
- Fix possible error when cleaning up structures at the end of a run.

### Added

- Added new option `num_characters` to determine how many characters to include
  in the generated world.
  - Character selection options behave the same, except we only choose
    `num_characters` characters instead of all included characters now.
- Added new options to specify item, upgrade, gold and XP drop weights.
  - Weights are used to randomly create a pool of the above items for all unfilled
    locations.
  - The default value of the weights are chosen to give the following distribution:
    - 40% Items
    - 40% Upgrades
    - 10% Gold
    - 10% XP
  - Further, the weights per-rarity for items and upgrades are chosen to give a
    distribution of items roughly matching the base game.

### Changed
- Legendary loot crate locations are no longer classified as `EXCLUDED`, and progression
  and useful items may now be placed at them.
  - This was the source of several fill bugs, and the easiest way to fix this was to
    just make them normal locations.
  - These were originally excluded because it was assumed they would be difficult to
    get, and could lead to blocks in multiworlds. In practice, players can get strong
    enough to easily kill elites/bosses with the amount of items in the pool.

### Removed

- The `item_weight_mode` option has been removed, as it's no longer relevant with the
  new weight options.
  - The weight presets can be replicated by either:
    - Keeping the weights as their default values (`option_default`).
    - Setting some/all weights to be random (`option_chaos`).
    - Setting some/all weights manually ('`option_custom`).
- The `Number<Common/Uncommon/Rare/Legendary>Upgrades` options have been removed, as
  they are no longer relevant with the new weight options.


## [0.7.2] - 2025-02-11

### Fixed

- Fixed not being able to reach the AP connect button on the main menu when scrolling up
  through the menu options with a controller or the keyboard.
- Fixed typos in the options descriptions and the setup guide.

### Changed

- Added more logging to the lock shop slot button-related logic to try and track down a
  recurring issue where the buttons are disabled despite starting options.

## [0.7.1] - 2025-01-28

### Fixed

- Fix it being possible to lock shop slots without the appropriate shop lock AP item by
  using the controller/keyboard button bound to lock items instead of pressing the UI
  button.

## [0.7.0] - 2025-01-23

### Added

- Added new option `enable_enemy_xp`, which controls whether enemies will grant XP when
  killed.
- Added new option `gold_reward_mode`, which controls how gold items are given to the
  player. This has two values:
    - `one_time` (`0`): Gold items are only given to the player once per game. This is
      the same behavior as in previous versions.
    - `all_every_time` (`1`): At the start of each run, the player is given ALL gold
      received.
- Added new option `xp_reward_mode`, which controls how XP items are given to the
  player. This has two values:
    - `one_time` (`0`): XP items are only given to the player once per game. This is
      the same behavior as in previous versions.
    - `all_every_time` (`1`): At the start of each run, the player is given ALL XP
      received.

### Changed

- Sorted options into option groups for easier viewing on WebHost.
- Removed some of the logs from the previous update. They were lagging the game and
  adding noise in the log files, making it hard to debug other issues.

## [0.6.0] - 2025-01-12

### Added

- Added configuration file for the client mod to save some settings outside of the game.
  - The configuration file is located at
    `%APPDATA%/configs/RampagingHippy-Archipelago/ap_config.json`.
- The last used server, player name, and password are now all saved to the configuration
  file when successfully connecting to a server, and are loaded from the file when
  opening the game.
- The mod now logs a lot more detail around sending and receiving checks, to help debug
  issues with checks not sending.

## [0.5.4] - 2024-12-21

### Fixed

- Fixed the game crashing when starting a run if the player receives enough XP from the
  multiworld to level up.
  - This seems to be related to Brotato updating to Godot 3.6 with the 1.1.8.0 release.

## [0.5.3] - 2024-12-15

### Fixed

- Baby, Vagabond, Technomage, and Vampire are now all properly categorized as base game
  characters when generating games.
- Fixed a bug where the game could require more wins to goal than the number of
  available characters if the Abyssal Terrors DLC was not enabled.
- HOTFIX: If the game detects the above bug when loaded, it will set the number of wins
  required to 44 so the game is winnable. This will likely be removed in a later patch.
- The "Starting Characters" option is now a `Choice` instead of a `TextChoice`, so
  user-defined values are no longer accepted (which was always the intent).

### Changed

- Updated install instructions in README and the AP setup guide to include setting up
  the game using:
  * Epic Games Store
  * Steam via Steam Workshop
  * Steam via manual setup (the process is now different)

## [0.5.2] - 2023-11-23

### Fixed

- Fixed game not opening on 1.1.7.1 Brotato release due to internal changes to the main
  menu layout.

## [0.5.1] - 2024-11-11

### Fixed

- Health pickups ("fruits") are no longer replaced with AP items.
- Fix AP items being dropped without the required number of wins for the slot.
- AP item progress HUD now properly dims when no more items are available.
- Update mod manifest with latest version so it appears in-game.

## [0.5.0] - 2024-10-28

### Addded

- Co-op mode can now be used. Progress will be made for all played characters
  simultaneously.
- Support for enabling Abyssal Terrors DLC and including its characters as
  checks.
- New options for setting default characters to:
  - Default characters from the base game and all enabled DLCs.
  - Random selection of characters from the base game and all enabled DLCs.
  - Default characters from the base game.
  - Random selection of characters from the base game.
  - Default characters from the Abyssal Terrors DLC.
  - Random selection of characters from the Abyssal Terrors DLC.

### Fixed

- Various internal fixes and changes to make the mod work with the "Abyssal
  Terrors" base game update.

## [0.4.0] - 2024-09-07

### Added

- (Internal) Added new utility for saving a Godot scene to an image. This helps a lot
  with creating scenes which use Brotato's shader and font.

### Changed

- The arrows in the Archipelago upgrade icon is now colored to match its tier.
- The Archipelago gift item icon now has a colored letter to match its tier.
- Resized all gift item icons to match the default loot box image.

### Fixed
- The run won icon on the player select screen is now an appropriate size.
- Removed logs that would cause the game to hang when connecting to a multiworld.
- Fix game freezing for a few seconds when connecting to a slot after winning a run.
- Fix shop lock buttons staying disabled after disconnecting from a multiworld.
- Fix number of starting shop lock buttons not matching options.
  - This unfortunately cannot be fixed for existing games, only for ones generated with
    this fix.
- Fix upgrades and items received being duplicated across slots if connecting to
  multiple servers/players in the same game instance.

## [0.3.0] - 2024-08-15

### Added
- The "Lock" buttons in the shop can now be added as items in the randomizer.
  - Two new options control if the buttons are randomized, and how many.
  - If enabled, the buttons will disabled until the corresponding item is received.
  - The lock buttons are progressive, so you will always receive the button for the
    first shop slot, then the second, etc.

### Changed
- Resized the Archipelago logos used in various parts of the mod to make them closer in
  size to similar images.
- Added a black border to the logo used in-game to make it stand out better.

## [0.2.1] - 2024-08-05

### Fixed

- Fixed the number of items and locations mismatching with certain option combinations.

## [0.2.0] - 2024-07-18

### Added
- New option: "Include Characters", to include/exclude certain characters from the world
  if players don't want to play as them.
  - Characters not included in the option will not have an item to unlock them, and
    their run and wave complete checks will be excluded from the world.
  - Currently, the option is defined in the YAML only, NOT on the options page. This is
    an Archipelago core limitation.

### Changed
- World generation will now remove Brotato items and upgrades from the Archipelago item
  pool if there are not enough locations.
  - This typically occurs if too few characters are included with the new "Include
    Characters" option.
- Legendary loot crate drops are now marked as `EXCLUDED`, to account for how
 infrequently they drop.  
 - This may be reverted in a future update.

## [0.1.0] - 2024-07-07

### Added
- Loot crate drops are now organized into "groups", which are not dropped by the game
  until a certain number of wins are obtained.
  - The number of normal and legendary loot crate groups can be configured by two new
    options added for them.
  - Loot crates are evenly distributed among the groups, with a bias towards earlier
    groups if there's excess.
  - Each group requires a certain number of wins before the game will drop them, which is
    calculated by dividing the number of groups by the number of required victories for
    goal completion. The first group is always unlocked at the start of the game.
    - For example, if the world requires 20 wins and has 10 common crate drop groups, the
      first group will be unlocked from the start, the second after two wins, the third
      after four wins, etc.
    - If the options specify more groups than the required number of wins, the number of
      groups is clamped to the number of wins.
- The weights of Brotato item tiers (Common/Uncommon/Rare/Legendary) can now be
  configured via new options:
  - `Default` uses a weights that tries to match Brotato's item tier drop chances.
  - `Chaos` uses random weights for the tiers.
  - `Custom` uses user-specified weights.
- Added new options to let the user set item rarity weights (see `Custom` option above).
- Add new panel to the character select screen to show info on the multiworld progress if connected:
  - Number of runs completed and how many are needed for your goal.
  - The number of loot crate checks found, available, and total.
  - How many wins are needed to unlock the next set of loot crates.
  - The number of shop slots available.
- Add an AP icon to each character on the character select screen that you've won a run with.
- Add new HUD elements to show the number of progress towards loot crate checks.

### Changed
- (Internal) Broke the large class `BrotatoApSession` into multiple smaller "progress"
objects for better organization and readability.
- (Internal) Removed old game state tracker and replaced with simpler class to just
  check when runs and waves start and finish.
- (Internal) AP client now handles `RoomUpdate` commands.
- (Internal) Rename `BrotatoApSession` to `BrotatoApClient`.
- (Internal) Rename `ApPlayerSession` to `GodotApClient`.
- Options descriptions now use reStructuredText formatting to make them look nicer.
- Updated names of all options to be shorter and have a more consistent style.
- Reworded some option descriptions to reflect changes to the randomizer and make the
  options clearer.
- `(Legendary) Loot Crates per Check` has been renamed to `(Legendary) Crate Pickup
  Step`.
- `Number of normal crate drop locations` has been renamed to `Loot Crate Locations`.
- `Number of legendary crate drop locations` has been renamed to `Legendary Loot Crate
  Locations`.
- Default value for `(Legendary) Crate Pickup Step` is now 1 instead of 0.
  - 0 was a nonsensical value for this option.
- Archipelago password text is now hidden by default, with a button to toggle.
- Archipelago connect menu now shows correct server and player entered.
  - This is still reset when the game exits, however (for now).

### Fixed
- XP and gold given to player is now properly tracked between connections to the
  multiworld.
- Brotato items other than common items are now included in the Archipelago item pool.
- Archipelago connect button on the main menu can now be navigated to with controller
  and keyboard.
- Archipelago connect menu can now be navigated with controller and keyboard.
- Completing wave 20 while going into endless mode now counts as a win.
- Update minimum Archipelago version to 0.5.0 for .apworld and the mod.

### Removed
- Removed the unused option `Shop items`.
- Removed the related shop item locations, they were never used.

## [0.0.6] - 2024-03-27

### Added
- Added AP logo image to the connection menu to show the state of the connection.
- Connection menu now shows an error message when a connection error occurs.
- (Internal) Mod now properly detects if the player quits a game early or restarts it.
  - This is a needed change to ensure they are given gold and XP items at the right time
    (see `Changed` section below).
- (Internal) Total gold and XP given to the player is now tracked using two data storage entries
  per Brotato player in the multiworld.
  - Another needed change to support giving players gold and XP items only once. Using
    data storage lets us track the value outside the game.

### Fixed
- Connection to server should properly handle connection errors now.
- Connection to server now times out if it can't reach the server.

### Changed
- Gold and XP items are now given to players once in their current run or the next run
  after they receive the item, not in every run.
  - This should keep players from getting too strong too fast and trivializing their
    playthrough.
- Connecting to multiworld no longer needs to reconnect to the server if already connected.
  - This makes the process more closely follow the [Archipelago Connection
    Handshake](https://github.com/ArchipelagoMW/Archipelago/blob/main/docs/network%20protocol.md#archipelago-connection-handshake).
- (Internal) - Split out WebSocket connection from multiworld connection, since both were
  getting to be too complex for a single class.

## [0.0.5] - 2024-01-25

### Fixed
- Fix bug in rules generation where all locations were viewed accessible from the start.
- Fix bug where character accessed rule checked if Demon was unlocked instead of the
  relevant character.
- Fix progression items being placed in legendary loot crate drop locations.
  there.
  - Note: Unlike the intended change in 0.0.4, the location type is back to `DEFAULT`,
    and the apworld uses a manual `item_rule` for now that prevents `progression` and
    `progression_skip_balancing` items from being placed at these locations.. This may
    be changed in the future, however currently marking the locations as `EXCLUDED`
    causes issues in world generation.


## [0.0.4] - 2024-01-10

### Fixed
- Fix consumables not spawning when playing vanilla with the mod installed.
- Fix character select menu not loading when playing vanilla with the mod installed.

### Changed
- Change "Legendary Loot Crate <x>" location progress type from `DEFAULT` to `EXCLUDED`.
  These are too difficult to get for them to hold progression items.

## [0.0.3] - 2024-01-06

### Fixed
- The client mod can now connect to servers hosted both with and without SSL (aka using
  `wss://` and `ws://`).
  - The mod will attempt to connect using `wss://` first, then fall back to `ws://` if
    the first connection fails.
- Fix an issue where the client mod dropped incoming messages above a certain size (~64
  KB).
- Fix the game freezing for several seconds if large amounts of items were received all
  at once. For example, if the game was released.
- Random character generation should now work properly on all supported versions of
  Python (3.8 through 3.11).

### Changed
- Add several checks to the client mod to check if the game is connected to a
  MultiServer before doing any Archipelago-specific actions.
  - This prevents any issues when playing the game with the mod installed, but not
    connected to a server. i.e. playing in "vanilla" mode.
- Several internal changes were made to follow updated Archipelago development
  guidelines and to make the code better organized overall.

## [0.0.2] - 2023-10-27

### Fixed
- Fix generating games failing when using Python 3.11 and the random starting character
  option.
- Fix player name being passed as the password field when connecting to the server.

### Changed
- Use `self.random` when generating games instead of `self.multiworld.random`, to match
  new Archipelago API changes.

## [0.0.1] - 2023-10-15

### Added

- Initial release of both the apworld and the client mod for Brotato. This is a minimal
  working implementation that should be usable as a full game, but there are likely bugs
  and balance issues, and not all planned features are included yet.
- This release of the randomizer implements:
    - Goal: Win a certain number of runs with different characters.
    - Options:
        - How many run wins are needed for victory.
        - The number of starting characters.
        - Whether to start with the default characters or a random selection.
        - Which waves count as checks when completed.
        - The number of normal and legendary loot crate drops which count as checks.
        - The number of upgrade items to include in the pool.
        - The number of shop slots to start with. The remaining slots will be added to
          the item pool.
    - Locations:
        - Complete waves with different characters.
        - Win runs with different characters.
        - Pick up regular and legendary loot crates during waves. 
            - Loot crates are replaced with special Archipelago consuamables until all
              relevant locations are found.
            - There are separate items for regular and legendary loot crates.
    - Items:
        - Common, Uncommon, Rare and Legendary non-weapon items.
        - XP drops. Values are: 5, 10, 25, 50, 100, and 150.
        - Gold drops. Values are: 10, 25, 50, 100, 200.
        - Shop slots.
        - Characters which are not unlocked by default.
        - "Run Won": A special item for tracking how many runs the player has won.
    - Logic for placing locations sanely.
- This release of the client mod implements:
    - An Archipelago WebSocket client.
    - Hooks into Brotato to add the received items listed above and detect when
      locations are checked.

[unreleased]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.18.2...HEAD
[0.18.2]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.18.1...v0.18.2
[0.18.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.18.0...v0.18.1
[0.18.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.17.2...v0.18.0
[0.17.2]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.17.1...v0.17.2
[0.17.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.15.2...v0.16.0
[0.15.2]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.14.1...v0.15.0
[0.14.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.7.1...v0.8.0
[0.7.2]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.5.4...v0.6.0
[0.5.4]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.0.6...v0.1.0
[0.0.6]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/SpenserHaddad/Brotato-ArchipelagoClient/releases/tag/v0.0.1
