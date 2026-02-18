# Update v5.0

## ⚠️ **This update contains breaking changes.**

**ADDED / CHANGED**

- **[Race Events System](https://github.com/zThana/RacesOfThana/wiki/%235-Race-Events)** - Complete rewrite of the race
  mechanics system with a condition/trigger/action framework. View everything in
  the [wiki](https://github.com/zThana/RacesOfThana/wiki/%235-Race-Events).
- **Custom Mechanics System** - Reusable mechanics that multiple races can use.
    - Configure in `mechanics/` subfolder.
    - **Reverse Water Breathing (Experimental)**: Custom brewing recipe that grants water races
      temporary land survival. Uses persistent metadata (`racesofthana-reverse_water_breathing`).
- **Enhanced Debug Commands**:
    - `/races debug mechanic <condition> [player]` - Test any condition.
    - `/races debug attributes [player]` - View all attributes, modifiers, and base values. Only shows non-default
      values for clarity.
    - `/races debug race` - Comprehensive race information display (now safely handles missing GUI items).
- **Updated Custom Attributes** - Cleaner, more intuitive configuration.
    - **SWIM_SPEED**: `<value>:<mode>` format (e.g., `1.5:MULTIPLY`, `2:ADD`). Legacy decimals still supported.
    - **FLIGHT**: `<maxY>:<mode>` format (e.g., `80:BELOW`, `100:ABOVE`). Legacy decimals still supported.
- **More Default Races**: Updated with better examples.
- **A lot more..**

⚠️ **BREAKING CHANGES**

- **Damage System Removed**: The old decimal-based `damage` section is **completely removed**. All damage causes (
  `VAMPIRE`, `NYCTOPHOBIA`, `IN_WATER`, `OUT_OF_WATER`, `LAVA`, `FIRE`, `FALL`) must be migrated to the `events`
  system.
- **Decimal Modifiers Removed**: Attributes like `VAMPIRE: 1.01`, `NYCTOPHOBIA: 1.02` no longer work. Use event
  conditions like `IS_IN_SUNLIGHT`, `IS_OUTSIDE`, `HOLDING_ITEM:TORCH`.
  The [wiki](https://github.com/zThana/RacesOfThana/wiki/%235-Race-Events) provides replacement examples.
- **Configuration Structure**: Race files now require an `events:` section instead of `damage:`. All races must be
  updated. The [wiki](https://github.com/zThana/RacesOfThana/wiki/%235-Race-Events) provides replacement examples.

**Migration Example:**

**Old (v4.x):**

```yaml
damage:
  enabled: true
  causes:
    VAMPIRE: 1.03  # .01 = helmet protection, .02 = fire resistance, .03 = either
    NYCTOPHOBIA: 1.03
```

**New (v5.0):**

```yaml
events:
  enabled: true
  VAMPIRE_SUNLIGHT:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE
        - none-of:
            - WEARING_ITEM:HELMET
            - HAS_POTION:FIRE_RESISTANCE
    actions:
      - damage: 2.0
      - actionbar: "&c&l☀ &cThe sunlight burns you![100]"

  NYCTOPHOBIA_DARKNESS:
    trigger: PER_SECOND
    conditions:
      all-of:
        - LIGHT_LEVEL:<4
        - none-of:
            - HOLDING_ITEM:TORCH
            - HAS_POTION:NIGHT_VISION
    actions:
      - damage: 2.0
      - actionbar: "&8&l🌑 &8The darkness terrifies you![100]"
```

See the [Migration Guide](https://github.com/zThana/RacesOfThana/wiki/%235-Race-Events) and updated default race files
for complete examples.

**FIXED**

- `/setrace` did not display the target's name.
- All sections can now be removed from a race's file without it spamming console.
- The SWIM_SPEED attribute did not work as intended.
- The plugin could not be reloaded when renaming a race's file while an online player is set to that race.
- `_MODIFIER` attributes now properly apply as modifiers instead of base values.
- Attribute base values no longer round to integers.
- `/races debug race` handles missing GUI items without errors.
- Properly cancels old sound listeners when race changes.
- Updated many deprecated API calls.
- All persistent data now uses `racesofthana-` prefix for consistency.

**MISC**

- Optimized attribute application.
- PlayerMoveEvent is no longer listened to and checks are instead done on a more efficient scheduler.
- Attributes are now more efficiently applied to a player.

# Update v4.0

## Races & Race Configuration

- Every race is now made out of modules instead of simply being 1 big fetched file. Speaking of fetching; players are
  now cached internally.
- Each module can be individually toggled on or off. It can now also simply be left out of the file altogether. Gone are
  the times of required sections! The only exception to this is the race display name.
- When enabling modules, some settings may be required. If they're not present in the configuration file despite the
  module being enabled, it'll be done for you using default settings. For example, if you have potion effects enabled
  but the bubbles setting is not present, it'll default to false.
- `race.temp-op` has been removed and the `race-location` module has been renamed to `location`. Additionally,
  `race-location.location` has changed to `location.spawn-location`.
- A race item can now also have a player's head as skull by simply using `player:<playername>` as material.
- All `commands.race-commands-day/night/death/respawn/change` have changed to `commands.day/night/death/respawn/change`.
- All `permissions.permissions-permanent/day/night` have changed to `permissions.permanent/day/night`.

### Potion Effects

- `potions.ambient` can be set to true/false depending on whether you want the potion effects to show up in the player's
  inventory.
- `refresh-tick-rate` and `effect-duration` have been removed. Potion effects are now given permanently as long as the
  conditions are right.
- Race potion effects can no longer be removed using milk. Splash potions and drinking milk now also respect the
  `potions.override` setting.

### Attributes

- All vanilla attributes can now have a modifier. These are added onto the attribute and do not set the base value of
  that attribute, allowing other plugins to do that instead without clashing with Races of Thana. This also allows you
  to easily stack it with other plugins, for example if you have classes which alter a player's health as well. For
  example, another plugin could set a player's base health to 22 but the player's race makes them squisher which should
  always negate 2 hearts:

```yaml
attributes:
  enabled: true
  permanent:
    - GENERIC_MAX_HEALTH_MODIFIER: -4 # regardless of the base health, they will always have 2 full hearts subtracted
```

This works with any vanilla attribute, so you could also do `GENERIC_SCALE_MODIFIER: 0.3`, `GENERIC_ARMOR_MODIFIER: 4`,
etc.

- Additionally, for all generic attributes (anything that starts with "GENERIC_"), you can leave it out. So
  `MAX_HEALTH: 20` will work just fine.

> **Note:** In v4.0.7+, the old VAMPIRE and NYCTOPHOBIA attributes with decimal modifiers have been completely removed
> and replaced by the Race Events system. See the v4.0.7 breaking changes section above.

- A new attribute for flight ("FLIGHT") has been introduced. The value determines which height flight will be disabled
  at. For example, `FLIGHT: 80` will enable flight for the race until they hit y80, which will cause them to drop down.
  Note that as soon as they enter < y80 again, flight will be re-enabled which prevents fall damage and also enables
  them to fly again mid-fall.
  1.01: You may only fly above the y value.
  1.02: You may only fly below the y value.
- A new attribute for swim speed ("SWIM_SPEED") has been introduced. The value determines how the speed will be
  manipulated:
  1.01: Speed will be added.
  1.02: Speed will be subtracted.
  1.03: Speed will be multiplied.

## Commands & Permissions

- The aliases "traces", "thanar", and "thanaraces" for the main command have been removed.
- The `/race debug` command has been updated and is now more organized. Settings not in the race's file won't appear
  anymore for tidiness.
- You can now use `/races debug` if you have the `racesofthana.debug` permission. Being an OP is no longer necessary.
- Added a callback command (`/racesofthanacallback`) for internal use. It's not meant to be used as a regular command
  and will do nothing if you manually use it.
- Using the callback feature, `/races debug` now has a few clickable messages.
- `/races about` has been removed.
- You can now toggle race chat with `/racechat`.
- You'll need the `racesofthana.token.give` permission to give the token to someone.
- You'll need the `racesofthana.token.set` permission to modify the race token in-game using the new `/races token set`
  command.
- `racesofthana.token.*` grants `racesofthana.token`, `racesofthana.token.use` and `racesofthana.token.give`.
- `/races setspawn <race>` has changed to `/races setspawn <race> [level] [teleportOnLogin] [teleportOnDeath]`. If no
  level is provided, it'll set the spawn location of the base race.

## Messages & lang.yml

- The lang.yml file has been completely revised. It now also supports PAPI so you can use any placeholder.
- You'll need to redo the previous messages, except for the prefix. I recommend you to save these before updating the
  plugin, just in case.
- All messages have been updated to no longer forcefully include the prefix. If you'd like to use the plugin's prefix
  regardless, you can use `%prefix%` in any message within the lang.yml file which will parse the configured prefix. If
  you don't want a message to appear, set it to "".

## Hooks & hooks.yml

- All hooks have been moved from the config.yml file to the hooks.yml file.
- CombatLogX is now supported and can be modified within the hooks.yml file.

```yaml
combatlogx:
  enabled: true
  prevent-in-combat:
    home-teleport: true
    change-race: true
    teleport-message: "&cYou cannot teleport to the race spawn while in combat!"
```

## In-game GUI Editor

- A new in-game GUI editor has been introduced. You can now modify the config.yml, lang.yml, hooks.yml, and any race
  files using the `/races editor` command. Autocomplete is still available for your convenience.

## Config Settings & config.yml

- The `motd-enabled` setting has been removed in favor of `update-reminder`. More about that below.
- The `sound-volume` setting has been removed as the and pitch can now be configured for each individual sound.

## Update Checker

- A new `update-reminder` setting is available in `config.yml`. While set to true, it'll tell you whether you're on the
  latest version or if there's an update available.
- When a new version is available, the update notice will include a clickable link to the plugin's page.

## Events & Triggers

- `RaceChangeEvent` now works as intended and properly respects being cancelled.

## API

- ??

## Bugfixes

- The lang.yml file properly reloads using `/races reload`.
- Race displaynames would sometimes not properly be displayed if hex colors were being used.
- The race selection GUI can now be used by multiple players at once.

## Levels & Experience

I'm very happy to announce that Races of Thana now supports levels.
You can customize the formula used to calculate the amount of experience needed to level up for each level, up to the
set level cap. This is the default configuration found in the `config.yml` file and serves as an example:

```yaml
levels:
  enabled: true
  # level 1 requires 85 XP, level 2 requires 180 XP, level 3 requires 285 XP, and so on
  formula: 50 + (25 * level) + (10 * (level ^ 2))
  level-cap: 100
```