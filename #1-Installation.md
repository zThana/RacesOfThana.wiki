Races of Thana requires the [Spigot](https://www.spigotmc.org) or [Bukkit](https://bukkit.org) API. Popular alternatives
such as [Paper](https://papermc.io) and [Purpur](https://purpurmc.org) are not supported.

## Plugin Installation

Races of Thana is only available on SpigotMC through [this](https://www.spigotmc.org/resources/59110) link.

1. Drag and drop the RacesOfThana.jar file into your plugins/ folder.
2. Start/Restart your the server.

## Dependencies

The only hard (required) dependency is a [Vault](https://www.spigotmc.org/resources/34315)/a permissions manager. All other dependencies are soft dependencies (not required)
unless you want to make use of a certain feature.

- Permission Manager: Used for internal permissions & manages permissions of players part of a race.
  Supported: [Vault](https://www.spigotmc.org/resources/34315), [LuckPerms](https://www.spigotmc.org/resources/28140), [UltraPermissions](https://www.spigotmc.org/resources/42678)
- [Citizens](https://www.spigotmc.org/resources/13811): Race tokens & race changer NPC (trait)
- [PlaceholderAPI](https://www.spigotmc.org/resources/6245): Placeholders
- [LoreAttributesRecoded](https://www.spigotmc.org/resources/16177): Race-exclusive items

## Next Steps

Once your server has installed the plugin, all configuration files will be generated and located
inside `plugins/RacesOfThana/`.

`races/` (subfolder), `config.yml`, `hooks.yml`, `lang.yml`, `players.yml`, `pvpconfig.yml`

The `races/` subfolder will contain several .yml files which are default races to give you a preview of what's possible.