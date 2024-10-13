> [!IMPORTANT]
> This page documents race configuration for the big 4.0 update.

> A complete race configuration file example is provided on the bottom of the page. All examples provided within the
> documentation of modules are based on that file.

# Modules

> `display-name` will be displayed when using the `%racesofthana_player_race_displayname%` placeholder.
> `token-cost` is the amount of race tokens the player must have in their inventory to change to that race within the race GUI.

> [!NOTE]
> Each module requires you to set `enabled` to `true`. This defaults to false when not present.

## Commands

These commands are executed through certain events. The time-based events (day/night) are triggered once per world when
the tick is in between 23850 and 12300. So if there's player in the world when the time ticks to 23850, it'll trigger
the day commands for all players of that race (and do the same for every other race).

```yaml
commands:
  enabled: true
  day:
    # These commands will be triggered when it turns day in the world the player is in.
    - tellraw %player_name% {"text":"The forest whispers to them","color":"green"}
  night:
    # These commands will be triggered when it turns night in the world the player is in.
    - tellraw %player_name% {"text":"The moonlight guides their path","color":"blue"}
  change:
    # These commands will be triggered when the player changes to this race.
    - bc %player_name% became a(n) %player_race_displayname%!
  death:
    # These commands will be triggered when the player dies.
    - tellraw %player_name% {"text":"You have fallen in battle","color":"red"}
  respawn:
    # These commands will be triggered when the player respawns.
    - tellraw %player_name% {"text":"You have been reborn","color":"green"}
```

## Permissions

This is a per-race permission manager which requires a permission manager [(see dependencies)](https://github.com/zThana/RacesOfThana/wiki/%231-Installation#dependencies).

This supports negated permissions if your permission manager supports that. You can also use this to restrict the player
from selecting and viewing certain races within the race selection GUI, even if it's done through your own
implementation.

> [!WARNING]
> This is purely permission-related. If you grant an user access to `/fly` during the day, it might not automatically be
> turned off when it turns night. This fully depends on how permission nodes interact with that respective plugin.

```yaml
permissions:
  enabled: true
  permanent: # these nodes are granted at all times
    - nature.sense
    - archery.master
    - agility.boost
    - -negated.permission # example of a negated permission node
  day: # these nodes are granted during the day
    - nature.heal
  night: # these nodes are granted during the night
    - night.vision
```

## Attributes

You can give each race their own set of attributes.

### Vanilla Attributes

All vanilla attributes can be
found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html). [This](https://minecraft.fandom.com/wiki/Attribute) link provides more in-depth information about each attribute.

To add an attribute to a player, simply add it to the list and assign a value. For example, to give a player 18 hearts (1 full heart less than usual), you would do the following:

```yaml
attributes:
  permanent:
    - GENERIC_MAX_HEALTH: 18
```

We also want to make the player be able to swing faster, so we add the
`GENERIC_ATTACK_SPEED` attribute and make it twice as much as the default value (4.0) like so:

```yaml
attributes:
  permanent:
    - GENERIC_MAX_HEALTH: 18
    - GENERIC_ATTACK_SPEED: 8
```

We want to make the race slightly bigger during the day but shrink during the night, so we add the
`GENERIC_SCALE` attribute like so:

```yaml
attributes:
  permanent:
    - GENERIC_MAX_HEALTH: 18
    - GENERIC_ATTACK_SPEED: 8
  day:
    - GENERIC_SCALE: 1.2
  night:
    - GENERIC_SCALE: 0.8
```

To ensure maximum compatibility with other plugins, we'll use the `GENERIC_MAX_HEALTH_MODIFIER` attribute instead of
`GENERIC_MAX_HEALTH` and take a full heart away. We can also remove "GENERIC_" from the names. Once we're done, we should ensure it's enabled, so we end up with the following:

```yaml
attributes:
  enabled: true
  permanent:
    - MAX_HEALTH_MODIFIER: -2
    - ATTACK_SPEED: 8
  day:
    - SCALE: 1.2
  night:
    - SCALE: 0.8
 ```

### Vanilla Attribute Modifiers

Since v4.0, all vanilla attributes can now have a modifier. These are added onto the attribute and do not set the base
value of that attribute, allowing other plugins to be responsible for that without clashing with Race sof Thana.
This also allows you to easily stack it with other plugins, for example if you have classes which alter a player's
health as well. For example, another plugin could set a player's base health to 22 but the player's race makes them
squisher which should always negate 2 hearts:

```yaml
attributes:
  enabled: true
  permanent:
    # regardless of the base health, they will always have 2 full hearts subtracted
    - GENERIC_MAX_HEALTH_MODIFIER: -4
```

This works with any vanilla attribute, so you could also do `GENERIC_SCALE_MODIFIER: 0.3`, `GENERIC_ARMOR_MODIFIER: 4`,
etc.

Additionally, for all generic attributes (anything that startas with "GENERIC_"), you can simply leave it out.
So `MAX_HEALTH: 20` will work just fine.

### Custom Attributes

> [!NOTE]
> Many custom attributes make use of a decimal number to allow for more precise settings. Each setting is documented below.

#### SOFT_LANDING

Percentage-based feather falling without needing an enchantment. If you set it to 50, 50% of the fall damage will be negated. Set it to 100 and 100% of the fall damage will be negated. Make it a negative value to increase the damage instead.
Example usage for negating 80% of fall damage:

```yaml
- SOFT_LANDING: 80
```

#### VAMPIRE

Ignite (damage) when being outside in the sunlight. The value is the amount of damage per second. A negative value will heal the player instead.
Example usage for 1 full heart of damage per second:

```yaml
- VAMPIRE: 2
```

This attribute supports multiple settings by adding a decimal value. For example, when you set the attribute to
`VAMPIRE: 1`, you can select different settings by doing the following:

```yaml
- VAMPIRE: 1.01 # If a vampire is wearing a helmet, they will not take sun damage.
- VAMPIRE: 1.02 # If a vampire has fire resistance, they will not take sun damage.
- VAMPIRE: 1.03 # If a vampire is either wearing a helmet or has fire resistance, they will not take sun damage.
```

#### NYCTO

Nyctophobia is an extreme fear of night of darkness. This attribute is the opposite of vampire; when the player's area has a light level lower than 4, it'll deal damage to the player. The value is the amount of damage per second. A negative value will heal the player instead.
Example usage for 1 full heart of damage per second:

```yaml
- NYCTO: 2
```

This attribute supports multiple settings by adding a decimal value. For example, when you set the attribute to
`NYCTO: 1`, you can select different settings by doing the following:

```yaml
- NYCTO: 1.01 # When someone with nyctophobia is holding a torch, they will not take damage from darkness.
- NYCTO: 1.02 # When someone with nyctophobia has night vision, they will not take damage from darkness.
- NYCTO: 1.03 # When someone with nyctophobia is either holding a torch or has night vision, they will not take damage from darkness.
```

#### FLIGHT

This attribute allows the player to fly. The value determines which height flight will be disabled at. For example,
`FLIGHT: 80` will enable flight for the race until they reach y=80, which will cause them to fall down. Note that as soon as they enter < y=80 again, flight will be re-enabled which prevents fall damage and also enables them to fly again mid-fall.

```yaml
- FLIGHT: 80
```

This attribute supports multiple settings by adding a decimal value. For example, when you set the attribute to
`FLIGHT: 80`, you can select different settings by doing the following:

```yaml
- FLIGHT: 80.1 # You may only fly above the y value.
- FLIGHT: 80.2 # You may only fly below the y value.
```

#### SWIM\_SPEED

This attribute modifies the player's swimming speed. The value determines the base speed multiplier.
Example usage for a base speed multiplier of 1.5:

```yaml
- SWIM_SPEED: 1.5
```

This attribute supports multiple settings by adding a decimal value. For example, when you set the attribute to
`SWIM_SPEED: 1.5`, you can select different settings by doing the following:

```yaml
- SWIM_SPEED: 1.01 # Speed will be added.
- SWIM_SPEED: 1.02 # Speed will be subtracted.
- SWIM_SPEED: 1.03 # Speed will be multiplied.
```

```yaml
attributes:
  enabled: true
  permanent:
    - FLIGHT: 80.02
    - GENERIC_SCALE: 1.2
  day:
    - MAX_HEALTH_MODIFIER: 2
  night:
    - MAX_HEALTH_MODIFIER: 3
```

## Potion Effects

You can give each race their own set of potion effects.

All vanilla potion effects can be
found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffect.html).

> [!IMPORTANT]
> Potion effects start counting from 0, meaning that in order to give a player Speed 1, you'd have to assign "SPEED:0".

To add a potion effect to a player, simply add it to the list and assign a value. For example, to give a player Speed 1, you would do the following:

```yaml
potions:
  permanent:
    - SPEED:0
```

We also want to make the player see clearly in the dark, so lets give the player night vision during the night:

```yaml
potions:
  permanent:
    - SPEED:0
  night:
    - NIGHT_VISION:0
```

Lets give the player a jump boost during the day to allow them to be more agile. After that, we should enable the module:

```yaml
potions:
  enabled: true
  permanent:
    - SPEED:0
  day:
    - SPEED:0
  night:
    - NIGHT_VISION:0
```

## Sounds

Players can make different sounds depending on their race. This allows you to audibly tell players apart from each other.

You can specify your sounds by providing the namespace first. For example, `customnamespace:your_sound`.

All vanilla sounds can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html). All sound categories can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/SoundCategory.html).

You can configure their hurt, death, and idle sounds. The idle sound will be played at random intervals between the specified range.

```yaml
sounds:
  enabled: true
  hurt:
    # No need to provide the namespace for vanilla sounds.
    sound: ENTITY_ALLAY_HURT
    volume: 1.0
    pitch: 1.0
    # The category the sound should be played through.
    category: MASTER
  death:
    sound: ENTITY_ALLAY_DEATH
    volume: 1.0
    pitch: 1.0
    category: MASTER
  idle:
    sound: ENTITY_ALLAY_AMBIENT_WITH_ITEM
    volume: 1.0
    pitch: 1.0
    category: MASTER
    # The interval in seconds in which the idle sound should be played. Can also be a single number.
    interval: 5-10
```

## Damage & Immunity

You can change the way each race interacts with water, being out of the water, lava and fire.

```yaml
damage:
  enabled: true
  # Should we modify the player's health when they're in water?
  water:
    enabled: true
    # The amount of damage the player should take when they're in water. Set to a negative number to heal the player.
    damage: -2
  # Should we modify the player's health when they're out of water?
  out-of-water:
    enabled: false
    # The amount of damage the player should take when they're out of water. Set to a negative number to heal the player.
    damage: 0
  # Should we modify the player's health when they're in lava?
  lava:
    enabled: true
    # The amount of damage the player should take when they're in lava. Set to a negative number to heal the player.
    damage: 5
  # Should we modify the player's health when they're on fire?
  fire:
    enabled: true
    # The amount of damage the player should take when they're on fire. Set to a negative number to heal the player.
    damage: 4
```

## Combat

Water and lava is often not the only threat to players. You can also specify the allies of races.

Allies are not mutual unless specified within the other race's file.
In the example below, our race is allied with humans and dwarves meaning that our race will not be able to hurt humans nor dwarves, but unless the same is done within the configuration files of humans and dwarves, they're still able to hit this race.

The friendly fire setting allows you to enable or disable friendly fire for players within the same race. When set to true, players of this race can hurt one another. By default, this is set to false.

```yaml
combat:
  enabled: true
  friendly-fire: false
  allies:
    - human
    - dwarf
```

## Location

You can specify the spawn location of each race. This can either be used as a spawn point or as a teleport location when the player dies.
Players with the `racesofthana.spawn` permission node are also able to use `/races spawn` to teleport to this location.

This is easier to do through commands, which is why anyone with the `racesofthana.setspawn` permission node can use
`/races setspawn <race> [level] [teleportOnLogin (true/false)] [teleportOnDeath (true/false)]`.

When making use of the level argument, set it to 0 to make it the default spawn location.

```yaml
location:
  enabled: true
  # world:x:y:z:yaw:pitch
  spawn-location: 'world:100.5:64.0:-200.5:45.0:30.0'
  teleport-on-login: false
  teleport-on-death: false
```

## GUI Module

The GUI module allows for detailed customization of the race selection interface. This includes setting custom items, enchantments, item flags, and more.

To enable the GUI module for a race, set `enabled` to
`true` in the race's configuration file. The following is a simple example for the GUI module:

```yaml
gui:
  enabled: true
  display-name: "&6Race Name"
  material: DIAMOND_SWORD
  durability: 100
  lore:
    - "&7This is a custom lore line."
    - "&7Another lore line."
  enchantments:
    - SHARPNESS:5
    - UNBREAKING:3
  item-flags:
    - HIDE_ENCHANTS
    - HIDE_ATTRIBUTES
  slot: 0
```

### Item Configuration

- `enabled`: Set to `true` to enable the GUI module for the race.
- `display-name`: The name displayed for the item in the GUI. Supports color codes.
- `material`: The material of the item. All available material types can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
- `durability`: The durability value of the item. Useful for custom resource packs.
- `lore`: A list of lore lines for the item. Supports color codes.
- `enchantments`: A list of enchantments to apply to the item. Format is `ENCHANTMENT:LEVEL`.
- `item-flags`: A list of item flags to apply. All available item flags can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).
- `slot`: The slot in the GUI where the item will be placed. Set to `99` to hide the item.

### Custom Heads

To set a race's GUI item to a custom head, set the `material` to
`skull:` followed by the custom head value. I highly recommend using [Minecraft Heads](https://minecraft-heads.com). Pick a custom head and scroll to the bottom, copy the bottom value (under Minecraft-URL) and paste it after "skull:". For example:

```yaml
material: "skull:e2274bbf9f179002a1127c1730e470add89c26655b0556b484778f3430086424"
```

### Example Configuration

```yaml
gui:
  enabled: true
  display-name: "&6Warrior"
  material: "skull:e2274bbf9f179002a1127c1730e470add89c26655b0556b484778f3430086424"
  durability: 100
  lore:
    - "&7A brave warrior."
    - "&7Strong and fearless."
  enchantments:
    - SHARPNESS:5
    - UNBREAKING:3
  item-flags:
    - HIDE_ENCHANTS
    - HIDE_ATTRIBUTES
    - GLOWING
    - UNBREAKABLE
  slot: 0
```

This configuration sets up a custom head item with enchantments, item flags, and a specific slot in the GUI.

## Levels & Experience

Races of Thana supports race-specific levels & experience since v4.0. In order to use this system, you must have [ConditionalEvents](https://www.spigotmc.org/resources/82271) installed.

You can customize the formula used to calculate the amount of experience needed to level up for each level, up to the set level cap. For example:

```yaml
levels:
  enabled: true
  # level 1 requires 85 XP, level 2 requires 180 XP, level 3 requires 285 XP, and so on
  formula: 50+(25*level)+(10*(level^2))
  level-cap: 100
```

Thank you to Venion for the example below.

```yaml
# The following is a brief tutorial/example of how to set up a racial trait through ConditionalEvents using
# Races of Thana and PlaceholderAPI. This specific example is one that allows the Goblin race to go invisible for a while after they
# have been sneaking in the dark.
# First we give our event a name, this must be unique from other event names listed in our CE config.yml
GoblinSneak:
  # The type is repetitive, which means it will constantly check if the given conditions are true
  type: repetitive
  # If we use the repetitive type event we must also specify a repetitive time. This is in ticks, so for example in this event
  # the conditions are checked every 40 ticks, equal to every 2 seconds.
  repetitive_time: 40
  # Now we list our conditions
  conditions:
    # First we're going to check that the player is, in fact, a member of the Goblin race. Make sure to put the race in all-caps.
    - '%racesofthana_player_race% equals GOBLIN'
    # Next we'll check that the light level where the player is located is under a certain amount.
    - '%player_light_level% < 5'
    # Finally we check that the player is sneaking.
    - '%player_is_sneaking% equals true'
  # If all of these conditions are met, our actions will be carried out, defined below
  actions:
    default:
      - 'give_potion_effect: INVISIBILITY;200;1'

# For more information on the different conditions and actions you can use, check out the CE wiki:
# https://ajneb97.gitbook.io/conditionalevents
# Also you can check that your placeholders give the output you expect by using the parse commands listed on the PlaceholderAPI page
```

## Example race file

<details>

```yaml
display-name: '#aa60c7Elf'
token-cost: 2
commands:
  enabled: true
  day:
    - tellraw %player_name% {"text":"The forest whispers to them","color":"green"}
  night:
    - tellraw %player_name% {"text":"The moonlight guides their path","color":"blue"}
  change:
    - bc %player_name% became a(n) %player_race_displayname%!
  death:
    - tellraw %player_name% {"text":"You have fallen in battle","color":"red"}
  respawn:
    - tellraw %player_name% {"text":"You have been reborn","color":"green"}
  levels:
    3:
      enabled: true
      day:
        - tellraw %player_name% {"text":"The forest screams to them","color":"green"}
permissions:
  enabled: true
  permanent:
    - nature.sense
    - archery.master
    - agility.boost
  day:
    - nature.heal
  night:
    - night.vision
  levels:
    4:
      permanent:
        - elven.wisdom
gui:
  enabled: true
  display-name: "   #77abdb•• &8&m━━━━━&r #77abdb🧝 #77abdb&nElf&r #77abdb🧝 &8&m━━━━━&r #77abdb••"
  material: OAK_SAPLING
  durability: 0
  lore:
    - ''
    - " #77abdb🧝 #b8f8b8A race of graceful beings who"
    - " #77abdb🧝 #b8f8b8live in harmony with nature."
    - ''
    - " #77abdb🧝 #b8f8b8They have pointed ears, keen senses, and"
    - " #77abdb🧝 #b8f8b8are skilled in archery and magic."
    - ''
    - '   #77abdb•• ━━━━━ •• Effects •• ━━━━━ ••'
    - " #77abdb🧝 #b8f8b8Base Health: &c-\U0001F5A4\U0001F5A4"
    - " #77abdb🧝 #b8f8b8Passive: #77abdbNight Vision"
    - " #77abdb🧝 #b8f8b8Passive (Day): #77abdbSpeed I"
    - " #77abdb🧝 #b8f8b8Passive (Night): #77abdbJump Boost I"
  enchantments: [ ]
  item-flags:
    - HIDE_ATTRIBUTES
    - HIDE_UNBREAKABLE
  slot: 14
sounds:
  enabled: true
  hurt:
    sound: ENTITY_ALLAY_HURT
    volume: 1
    pitch: 1
    category: MASTER
  death:
    sound: ENTITY_ALLAY_DEATH
    volume: 1
    pitch: 1
    category: MASTER
  idle:
    sound: ENTITY_ALLAY_AMBIENT_WITH_ITEM
    volume: 1
    pitch: 1
    category: MASTER
    interval: 5-10
  levels:
    2:
      enabled: true
      hurt:
        sound: ENTITY_ALLAY_HURT
        volume: 1
        pitch: 1
        category: MASTER
      death:
        sound: ENTITY_ALLAY_DEATH
        volume: 1
        pitch: 1
        category: MASTER
      idle:
        sound: ENTITY_ALLAY_AMBIENT_WITH_ITEM
        volume: 1
        pitch: 1
        category: MASTER
        interval: 5-10
attributes:
  enabled: true
  permanent:
    - FLIGHT: 80.02
    - GENERIC_SCALE: 1.2
  day:
    - MAX_HEALTH_MODIFIER: 2
  night:
    - MAX_HEALTH_MODIFIER: 3
  levels:
    2:
      enabled: true
      day:
        - MAX_HEALTH_MODIFIER: 3
      night:
        - MAX_HEALTH_MODIFIER: 4
potions:
  enabled: true
  bubbles: false
  override: false
  ambient: false
  permanent:
    - NIGHT_VISION:0
  day:
    - SPEED:0
  night:
    - JUMP_BOOST:0
  levels:
    2:
      enabled: true
      day:
        - SPEED:1
      night:
        - JUMP_BOOST:1
combat:
  enabled: true
  friendly-fire: false
  allies:
    - human
    - dwarf
damage:
  enabled: false
  water-damage: false
  water-damage-amount: 0
  out-of-water-damage: false
  out-of-water-damage-amount: 0
  lava-damage: false
  lava-damage-amount: 0
  affect-fire: false
location:
  enabled: true
  spawn-location: 'world:200:70:200'
  teleport-on-death: false
  levels:
    2:
      enabled: true
      spawn-location: 'world:150:65:150'
      teleport-on-death: false
```

</details>