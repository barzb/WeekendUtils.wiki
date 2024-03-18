# Introduction

## Motivation

- Non-disruptive, non-destructive integration into projects
- Easy to use, easy to customize
- Data-driven, modular data containers
- Less dependencies, less boilerplate
- Less waiting and asynchronous callbacks
- UE Editor utilities assist developing with save games

## Philosophy

- One service to rule them all: `USaveGameService`
- Polymorphism: Project specific save/load behavior and serialization implementations
- Flexibility: Use any `USaveGame` implementation you want, but consider using `UModularSaveGame`
- Objects with restorable state don't need to know when saving and loading happens, they must only keep their state up-to-date

## Planned Improvements

- For big save games: Preload only header data to reduce memory usage
- Improved save/load request handling: See `USaveGameService::ProcessPendingRequests`

# Terminology of USaveGameService

### Saving

- The process of serializing + writing the current `USaveGame` object to a file

### Loading

- The process of reading and deserializing a save game file to a `USaveGame` object
- In most cases, this also means restoring the save game

### Restoring

- The process of applying the state stored in a `USaveGame` object to the game, thus recreating the saved game state
- This does not include traveling to the stored game map

### Traveling

- Usually, the save game stores which map it was saved in. Traveling into a restored save game means loading into this stored map
- Traveling can only be done for restored save games, which means that once the new level has loaded, all relevant objects in that world will restore their state from the save game

### Preloading

- The process of reading and deserializing a save game file to a `USaveGame` object, without restoring it's state
- This is usually done at application start, to populate the list of save games the player can load from, and to determine the most recent save game for continuing

# Architecture & Lifetime

## USaveGameService

- Central API for saving, loading and restoring save games
- Maintains lifetime of `USaveGame` objects
- Configurable via `USaveGameServiceSettings` in project settings
- Started by the first initialized world - before all actors receive `BeginPlay()`
- Shut down together with the game instance - after all actors receive `EndPlay()`
- Provides events for saving and restoring the game's state
- Provides API to lock/unlock saving and loading from game code

## USaveLoadBehavior

- Polymorphic sub-object, created and maintained by `USaveGameService`
- Knows about the used save game implementation and how data is written and read from it
- Behavior classes used in different game environments are defined in via `USaveGameServiceSettings` in project settings:
    - SaveLoadBehavior
    - PlayInStandaloneSaveLoadBehavior
    - PlayInEditorSaveLoadBehavior
    - AutomationTestSaveLoadBehavior
- It is recommended to create your own behavior classes early on, deriving from the default implementations
- The default implementations define `UModularSaveGame` as save game class implementation
- Defines which `USaveGameSerializer` class is used by the `USaveGameService`

### UDefaultSaveLoadBehavior

- Defines 8 save game slots:
```cpp
SaveSlotNames =
{
	"GameSlot1", "GameSlot2", "GameSlot3", "GameSlot4",
	"GameSlot5", "GameSlot6", "GameSlot7", "GameSlot8",
};
```
- Asynchronously preloads all save games at game start, then restores the most recent one as "CurrentSaveGame"
    - However: does not automatically travel to the restored game map
    - You can use `UCurrentSaveGame_VM` in your main menu to provide a "Continue" or "New Game" button

### UDefaultPlayInEditorSaveLoadBehavior

- Uses editor-relevant config values defined in the `USaveGameServiceSettings` in project settings
- By default, saves to and loads from "PlayInEditor" slot
    - This slot can also be overwritten locally by the `EW_PlayInEditorSaveGame` editor utility widget
- Loads and restores synchronously from the save game slot
    - This means that even in PIE, the save game is always there and level objects can start with a properly restored state without having to wait

## Save Game Presets

# Debugging

# Project Integration