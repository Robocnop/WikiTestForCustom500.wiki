# CustomSCP500 Plugin Wiki

## Translated Wiki

- [Français](https://github.com/Robocnop/WikiTestForCustom500/wiki/FrenchWiki)

## Introduction
The **CustomSCP500** plugin is a custom item system for **SCP: Secret Laboratory** that introduces new gameplay mechanics and enhancements to the popular game. This wiki will provide an overview of the plugin's features, configuration options, and usage instructions.

## Features
The **CustomSCP500** plugin adds several new SCP-500 items to the game, each with unique effects:

### SCP-500T
- Teleports the user either randomly or to the location of SCPs.
- Spawn locations can be configured in the plugin settings.

### SCP-500R
- Randomizes the user's inventory, providing a mix of items.
- Possible items are defined in the plugin configuration.

### SCP-500E
- Grants the user random effects, which can be positive or negative.
- Available effects are specified in the plugin settings.

### SCP-500B
- Changes the user's class to an opposite role.
- Opposite roles are mapped in the plugin configuration.

### SCP-500P
- Provides the user with rare items and boosts their health.
- Rare items are defined in the plugin settings.

## Configuration
The **CustomSCP500** plugin can be configured using the `Config` class. Here are some of the available options:

- **IsEnabled**: Determines whether the plugin is enabled.
- **Debug**: Enables or disables debug messages.
- **SCP500TSpawnLocations**: Defines the spawn locations for SCP-500T.
- **SCP500RSpawnLocations**: Defines the spawn locations for SCP-500R.
- **SCP500ESpawnLocations**: Defines the spawn locations for SCP-500E.
- **SCP500BSpawnLocations**: Defines the spawn locations for SCP-500B.
- **SCP500PSpawnLocations**: Defines the spawn locations for SCP-500P.
- **PossibleItems**: Specifies the list of possible items for SCP-500R.
- **PossibleEffects**: Specifies the list of possible effects for SCP-500E.
- **RareItems**: Specifies the list of rare items for SCP-500P.
- **OppositeClasses**: Maps the opposite roles for SCP-500B.

## Installation
To install the **CustomSCP500** plugin, follow these steps:

1. Install the required dependencies (e.g., Exiled).
2. Place the `CustomSCP500.dll` file in your plugin directory.
3. Configure the plugin settings in the `Config` class as needed.
4. Start or restart your server.

## Usage
Players can use the SCP-500 items by picking them up in the game. The effects will be triggered based on the specific item used.