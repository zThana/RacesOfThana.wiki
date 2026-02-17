# Race Events

> [!NOTE]
> Race Events were introduced in v4.0.7.
>
> Race Events allow you to create custom mechanics by defining **triggers** (when to check), **conditions** (
> what must be true/false), and **actions** (what happens).
>
> Events are configured directly in each race's YAML file under the `events:` section.

## Quick Reference

| Component       | Purpose            | Examples                                                                           |
|-----------------|--------------------|------------------------------------------------------------------------------------|
| **Triggers**    | When to check      | `PER_SECOND`, `PLAYER_MOVE`, `PLAYER_JOIN`, `ENTITY_DAMAGE`                        |
| **Conditions**  | What must be true  | `IS_IN_SUNLIGHT`, `HOLDING_ITEM:TORCH`, `HAS_POTION:SPEED:2:>100`                  |
| **Logic Gates** | Combine conditions | `all-of` (AND), `any-of` (OR), `none-of` (NOT)                                     |
| **Actions**     | What happens       | `damage: 2.0`, `temp_attribute: GENERIC_MOVEMENT_SPEED:0.05:60`, `sculk_sneak: 60` |

**Tip:** Use `/races debug mechanic <condition>` to test conditions!

## Basic Structure

Here's a simple example of a race event:

```yaml
events:
  enabled: true

  # Event name (you can name it anything)
  VAMPIRE_SUNLIGHT:
    # When to check (every second)
    trigger: PER_SECOND

    # What conditions must be true
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE

    # What happens if conditions pass
    actions:
      - damage: 2.0
      - actionbar: "&cYou're burning in sunlight![10,20,10]"
```

This creates a vampire that takes damage when in sunlight and outside, with an actionbar message that lasts 20 ticks (1
second).

The Race Events system uses four core concepts:

1. **Triggers** - When to check the event (e.g., "every second," "when player moves," "when player joins")
2. **Conditions** - Checks that must pass (e.g., "is the player in sunlight?", "is player holding a torch?")
3. **Logical Operators** - How to combine conditions (`all-of`, `any-of`, `none-of`)
4. **Actions** - What happens when conditions are met (e.g., deal damage, heal, send message)

## Logical Operators

Conditions can be combined using logical operators to create complex requirements:

### `all-of` (AND Logic)

**ALL** conditions in the list must be true.

```yaml
conditions:
  all-of:
    - IS_IN_SUNLIGHT
    - IS_OUTSIDE
```

*Result: True only if player is both in sunlight AND outside*

### `any-of` (OR Logic)

**ANY ONE** condition in the list must be true.

```yaml
conditions:
  any-of:
    - HOLDING_ITEM:TORCH
    - HAS_POTION:NIGHT_VISION
```

*Result: True if player has torch OR night vision (or both)*

### `none-of` (NOT Logic)

**NONE** of the conditions in the list can be true.

```yaml
conditions:
  none-of:
    - IN_WATER
    - WEATHER:RAINING
```

*Result: True only if player is NOT in water AND it's NOT raining*

### Nested Logic

You can nest logical operators for complex conditions:

```yaml
conditions:
  all-of:
    - IS_IN_SUNLIGHT
    - any-of:
        - WEARING_ITEM:DIAMOND_HELMET
        - HAS_POTION:FIRE_RESISTANCE
    - none-of:
        - IN_WATER
        - IN_BLOCK:GLASS
```

*Result: True if in sunlight AND (has helmet OR fire resistance) AND NOT (in water OR in glass)*

## Available Conditions

### Special Conditions

#### `NONE`

A special condition that always returns true. Use this for passive/always-active events that should fire every tick
without any conditions.

```yaml
events:
  enabled: true

  PASSIVE_REGEN:
    trigger: PER_SECOND
    conditions:
      - NONE
    actions:
      - heal: 0.5
```

> [!NOTE]
> The `NONE` condition is useful for race mechanics that should always be active, like passive healing or constant
> attribute modifications.

#### `IN_LAVA`

Checks if the player is standing in lava.

```yaml
- IN_LAVA
```

#### `IN_WATER`

Checks if the player is in water (swimming or submerged).

```yaml
- IN_WATER
```

#### `IN_MOISTURE`

Checks if the player is in a water-logged block or near hydrated blocks (kelp, seagrass, etc.).

```yaml
- IN_MOISTURE
```

#### `IN_HUMIDITY`

Checks if the player is in a high-humidity biome (jungle, swamp, mangrove, ocean, river, wetland).

```yaml
- IN_HUMIDITY
```

#### `IS_OUT_OF_WATER`

Checks if the player is NOT in water. Opposite of `IN_WATER`.

```yaml
- IS_OUT_OF_WATER
```

#### `IS_IN_SUNLIGHT`

Checks if the player is exposed to sunlight (has sky light and it's daytime).

```yaml
- IS_IN_SUNLIGHT
```

#### `IS_OUTSIDE`

Checks if the player has access to sky light (nothing blocking the sky above them).

```yaml
- IS_OUTSIDE
```

#### `IN_BLOCK:<BLOCK_TYPE>`

Checks if the player is standing in a specific block type.

```yaml
- IN_BLOCK:WATER          # Standing in water block
- IN_BLOCK:LAVA           # Standing in lava block
- IN_BLOCK:COBWEB         # Standing in cobweb
- IN_BLOCK:POWDER_SNOW    # Standing in powder snow
```

#### `IN_BIOME:<BIOME_NAME>`

Checks if the player is in a specific biome.

```yaml
- IN_BIOME:DESERT
- IN_BIOME:PLAINS
- IN_BIOME:DEEP_DARK
- IN_BIOME:CHERRY_GROVE
```

All biome names can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html).

## World Conditions

#### `WEATHER:<TYPE>`

Checks the current weather in the player's world.

```yaml
- WEATHER:RAINING         # Check if it's raining
- WEATHER:THUNDERING      # Check if there's a thunderstorm
```

#### `BELOW_Y:<NUMBER>`

Checks if the player is below a specific Y coordinate.

```yaml
- BELOW_Y:60              # Below Y=60
- BELOW_Y:0               # Below Y=0
- BELOW_Y:-32             # Below Y=-32
```

#### `ABOVE_Y:<NUMBER>`

Checks if the player is above a specific Y coordinate.

```yaml
- ABOVE_Y:100             # Above Y=100
- ABOVE_Y:200             # Above Y=200
```

### Player State Conditions

#### `HAS_POTION:<EFFECT_TYPE>`

Checks if the player has a specific potion effect. Supports advanced options for amplifier and duration.

**Basic Usage:**

```yaml
- HAS_POTION:NIGHT_VISION           # Has night vision at any level/duration
- HAS_POTION:SPEED                  # Has speed at any level/duration
- HAS_POTION:REGENERATION           # Has regeneration at any level/duration
```

**With Amplifier Level:**

```yaml
- HAS_POTION:STRENGTH:2             # Has Strength III or higher (level 2+)
- HAS_POTION:SPEED:1                # Has Speed II or higher (level 1+)
```

**With Duration (in ticks):**

```yaml
- HAS_POTION:NIGHT_VISION:>100      # Has night vision with MORE than 100 ticks remaining
- HAS_POTION:REGENERATION:<50       # Has regeneration with LESS than 50 ticks remaining
- HAS_POTION:SPEED:>=200            # Has speed with 200 or more ticks remaining
```

**With Both Amplifier and Duration:**

```yaml
- HAS_POTION:STRENGTH:2:>100        # Has Strength III+ with more than 100 ticks left
- HAS_POTION:SPEED:1:<50            # Has Speed II+ with less than 50 ticks left
```

> [!NOTE]
> Duration is measured in ticks (20 ticks = 1 second). Amplifier levels start at 0 (e.g., Speed II = amplifier 1).

All potion effect types can be
found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html).

#### `HOLDING_ITEM:<MATERIAL>`

Checks if the player is holding a specific item in their main hand.

```yaml
- HOLDING_ITEM:TORCH              # Holding a torch
- HOLDING_ITEM:DIAMOND_SWORD      # Holding a diamond sword
- HOLDING_ITEM:TRIDENT            # Holding a trident
```

#### `WEARING_ITEM:<MATERIAL>`

Checks if the player is wearing a specific item in ANY armor slot (helmet, chestplate, leggings, or boots).

```yaml
- WEARING_ITEM:DIAMOND_HELMET     # Wearing diamond helmet
- WEARING_ITEM:ELYTRA             # Wearing elytra
- WEARING_ITEM:GOLDEN_BOOTS       # Wearing golden boots
```

All material types can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

#### `HAS_METADATA:<KEY>`

Checks if the player has a specific persistent metadata key.

```yaml
- HAS_METADATA:water_breathing    # Has reverse water breathing metadata
- HAS_METADATA:custom_effect      # Has custom effect metadata
```

> [!NOTE]
> Metadata is set by race events and persists through server restarts. This is typically used internally by custom
> potions and effects.

#### `HAS_PERMISSION:<PERMISSION>`

Checks if the player has a specific permission node.

```yaml
- HAS_PERMISSION:races.vampire    # Has vampire permission
- HAS_PERMISSION:fly.enabled      # Has fly permission
```

### Event Conditions

These conditions check event-specific data and are most useful with corresponding triggers.

#### Damage Event Conditions

Used with `ENTITY_DAMAGE_BY_ENTITY` and `ENTITY_DAMAGE` triggers.

##### `DAMAGE_CAUSE:<CAUSE>`

Checks the cause of damage.

```yaml
- DAMAGE_CAUSE:FIRE              # Damage from fire
- DAMAGE_CAUSE:FALL              # Damage from falling
- DAMAGE_CAUSE:SUFFOCATION       # Damage from suffocation
- DAMAGE_CAUSE:DROWNING          # Damage from drowning
- DAMAGE_CAUSE:PLAYER_MELEE      # Damage from player attack
```

##### `DAMAGE_AMOUNT:<COMPARATOR><VALUE>`

Checks the amount of damage with numeric comparators.

```yaml
- DAMAGE_AMOUNT:>5.0             # More than 5 damage
- DAMAGE_AMOUNT:<2.0             # Less than 2 damage
- DAMAGE_AMOUNT:>=3.0            # 3 or more damage
- DAMAGE_AMOUNT:<=10.0           # 10 or less damage
- DAMAGE_AMOUNT:==5.0            # Exactly 5 damage
```

##### `DAMAGER_TYPE:<ENTITY_TYPE>`

Checks what type of entity dealt the damage.

```yaml
- DAMAGER_TYPE:PLAYER            # Damage from a player
- DAMAGER_TYPE:ZOMBIE            # Damage from a zombie
- DAMAGER_TYPE:SKELETON          # Damage from a skeleton
- DAMAGER_TYPE:CREEPER           # Damage from a creeper
```

##### `DAMAGER_NAME:<REGEX_PATTERN>`

Checks the name of the damaging entity using regex matching.

```yaml
- DAMAGER_NAME:.*Boss.*          # Damager name contains "Boss"
- DAMAGER_NAME:Zombie.*          # Damager name starts with "Zombie"
- DAMAGER_NAME:Player1           # Exact entity name match
```

##### `CRITICAL_HIT:true/false`

Checks if the attack was a critical hit.

```yaml
- CRITICAL_HIT:true
- CRITICAL_HIT:false
```

##### `VICTIM_HEALTH:<COMPARATOR><VALUE>`

Checks the victim's health before taking damage.

```yaml
- VICTIM_HEALTH:>10.0            # Victim has more than 10 health
- VICTIM_HEALTH:<5.0             # Victim has less than 5 health
```

##### `REMAINING_HEALTH:<COMPARATOR><VALUE>`

Checks the victim's health after taking damage.

```yaml
- REMAINING_HEALTH:>0            # Victim would survive the hit
- REMAINING_HEALTH:<=0           # Victim would die from this hit
```

##### `IS_LETHAL:true/false`

Checks if the damage would be fatal to the victim.

```yaml
- IS_LETHAL:true
- IS_LETHAL:false
```

#### Movement Event Conditions

Used with `PLAYER_MOVE`.

##### `DISTANCE_TRAVELED:<COMPARATOR><VALUE>`

Checks how far the player moved in one tick/event.

```yaml
- DISTANCE_TRAVELED:>0.5         # Player moved more than 0.5 blocks
- DISTANCE_TRAVELED:<0.1
- DISTANCE_TRAVELED:>=1.0        # At least 1 block moved
```

##### `VELOCITY:<COMPARATOR><VALUE>`

Checks the player's current movement velocity.

```yaml
- VELOCITY:>1.0                  # Moving faster than 1 block/tick
- VELOCITY:<0.5
```

##### `DIRECTION:<DIRECTION>`

Checks which direction the player is moving.

```yaml
- DIRECTION:FORWARD              # Moving forward
- DIRECTION:BACKWARD             # Moving backward
- DIRECTION:LEFT                 # Strafing left
- DIRECTION:RIGHT                # Strafing right
- DIRECTION:UP                   # Moving upward (jumping)
- DIRECTION:DOWN                 # Moving downward (falling)
```

##### `ON_GROUND:true/false`

Checks if the player is standing on a solid block.

```yaml
- ON_GROUND:true                 # Player on ground
- ON_GROUND:false                # Player in air/water/falling
```

##### `IN_LIQUID:true/false`

Checks if the player is in water or lava.

```yaml
- IN_LIQUID:true                 # Player in water or lava
- IN_LIQUID:false                # Player not in liquid
```

##### `Y_CHANGE:<COMPARATOR><VALUE>`

Checks vertical movement (positive = up, negative = down).

```yaml
- Y_CHANGE:>0                    # Player moving upward
- Y_CHANGE:<0                    # Player moving downward
- Y_CHANGE:>0.5                  # Large upward movement (jump)
```

##### `LAST_BLOCK_TYPE:<BLOCK_TYPE>`

Checks the block type the player moved from.

```yaml
- LAST_BLOCK_TYPE:GRASS          # Moved from grass block
- LAST_BLOCK_TYPE:STONE          # Moved from stone
- LAST_BLOCK_TYPE:WATER          # Moved from water
```

##### `TARGET_BLOCK_TYPE:<BLOCK_TYPE>`

Checks the block type the player moved to.

```yaml
- TARGET_BLOCK_TYPE:LAVA         # Moving into lava
- TARGET_BLOCK_TYPE:FIRE         # Moving into fire
- TARGET_BLOCK_TYPE:DEEP_DARK    # Moving into deep dark
```

#### Interaction Event Conditions

Used with `PLAYER_INTERACT`.

##### `INTERACT_ACTION:<ACTION>`

Checks the type of interaction (click type).

```yaml
- INTERACT_ACTION:RIGHT_CLICK
- INTERACT_ACTION:LEFT_CLICK
```

##### `INTERACT_HAND:<HAND>`

Checks which hand was used for interaction.

```yaml
- INTERACT_HAND:MAIN             # Main hand interaction
- INTERACT_HAND:OFF              # Off-hand interaction
```

##### `BLOCK_CLICKED:<BLOCK_TYPE>`

Checks the type of block clicked.

```yaml
- BLOCK_CLICKED:REDSTONE_BLOCK   # Clicked redstone block
- BLOCK_CLICKED:OBSIDIAN         # Clicked obsidian
- BLOCK_CLICKED:BARRIER          # Clicked barrier block
```

##### `BLOCK_FACING:<FACE>`

Checks which face of the block was clicked.

```yaml
- BLOCK_FACING:TOP               # Clicked top of block
- BLOCK_FACING:BOTTOM            # Clicked bottom of block
- BLOCK_FACING:NORTH             # Clicked north side
- BLOCK_FACING:SOUTH             # Clicked south side
- BLOCK_FACING:EAST              # Clicked east side
- BLOCK_FACING:WEST              # Clicked west side
```

## Condition Examples

### Example 1: Vampire in Sunlight

Damage vampires when they're in sunlight, unless they're wearing a helmet or have fire resistance.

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
            - WEARING_ITEM:DIAMOND_HELMET
            - WEARING_ITEM:IRON_HELMET
            - WEARING_ITEM:GOLDEN_HELMET
            - HAS_POTION:FIRE_RESISTANCE
    actions:
      - damage: 2.0
      - actionbar: "&cThe sun burns you![5,10,5]"
```

This example checks if the player is in sunlight and outside, and not wearing any helmet or having fire resistance. If
all conditions are met, it applies 2.0 damage and shows an action bar message for 10 ticks.

### Example 2: Nyctophobia (Fear of Darkness)

Damage players in darkness unless they have a light source or night vision.

```yaml
events:
  enabled: true

  DARKNESS_FEAR:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_OUTSIDE
        - none-of:
            - HOLDING_ITEM:TORCH
            - HAS_POTION:NIGHT_VISION
            - IS_IN_SUNLIGHT
    actions:
      - damage: 1.5
      - actionbar: "&8The darkness terrifies you![5,10,5]"
```

Players take damage in dark areas unless they are holding a torch, have night vision, or are in sunlight. The action bar
message is displayed for 10 ticks.

### Example 3: Water Breathing

Damage when out of water unless they have a specific potion or metadata.

```yaml
events:
  enabled: true

  OUT_OF_WATER_DAMAGE:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_OUT_OF_WATER
        - none-of:
            - HAS_METADATA:racesofthana-reverse_water_breathing
            - HAS_POTION:WATER_BREATHING
            - IN_MOISTURE
    actions:
      - damage: 1.0
      - actionbar: "&cYou need water![5,10,5]"
```

Players will be damaged if they are out of water and do not have the reverse water breathing metadata, water breathing
potion, or are not in moisture. The action bar message will remind them they need water.

### Example 4: Underground Dweller

Heal when underground, damage when in sunlight at high altitude.

```yaml
events:
  enabled: true

  UNDERGROUND_HEALING:
    trigger: PER_SECOND
    conditions:
      all-of:
        - BELOW_Y:50
        - none-of:
            - IN_LAVA
    actions:
      - heal: 1.0

  ALTITUDE_DAMAGE:
    trigger: PER_SECOND
    conditions:
      all-of:
        - ABOVE_Y:100
        - IS_IN_SUNLIGHT
    actions:
      - damage: 2.0
```

This example shows two events: one heals the player when they are below Y level 50 and not in lava, and the other deals
damage when the player is above Y level 100 and in sunlight.

### Example 5: Desert Wanderer

Thrive in deserts, suffer in humid biomes.

```yaml
events:
  enabled: true

  DESERT_BONUS:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IN_BIOME:DESERT
        - any-of:
            - IS_IN_SUNLIGHT
            - WEATHER:RAINING
    actions:
      - heal: 0.5

  HUMIDITY_WEAKNESS:
    trigger: PER_SECOND
    conditions:
      any-of:
        - IN_HUMIDITY
        - IN_WATER
    actions:
      - damage: 1.0
```

Players in the desert biome will heal slightly when in sunlight or when it is raining. However, they will take damage if
they are in water or in a high-humidity area.

## Event Structure

Each event has a **custom name**, a **trigger**, optional **conditions**, and a list of **actions**.

```yaml
events:
  enabled: true

  VAMPIRE_SUNLIGHT: # Custom event name (you can name this anything you want)
    trigger: PER_SECOND # When to run the event
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE
        - none-of:
            - HAS_POTION:FIRE_RESISTANCE
    actions:
      - damage: 2.0
      - actionbar: "&cYou are burning in the sun![5,10,5]"
```

> [!IMPORTANT]
> Events run **in the order they appear** in the file. Actions execute **in the order listed**.

## Triggers

Trigger names are **case-insensitive**. Use the exact trigger names below.

### Tick-Based Triggers

- `PER_SECOND` - Fires every 20 ticks (once per second)
- `PER_TICK` - Fires every tick (20x per second, use sparingly)

### Race-Specific Triggers

- `RACE_LEVEL_UP` - Fires when a player's race level increases
- `RACE_LEVEL_DOWN` - Fires when a player's race level decreases

### Player Triggers

- `PLAYER_MOVE`
- `PLAYER_JOIN`
- `PLAYER_QUIT`
- `PLAYER_RESPAWN`
- `PLAYER_DEATH`
- `PLAYER_INTERACT`
- `PLAYER_INTERACT_ENTITY`
- `PLAYER_CHAT`
- `PLAYER_COMMAND`
- `PLAYER_TELEPORT`
- `PLAYER_SNEAK`
- `PLAYER_SPRINT`
- `PLAYER_FLIGHT`
- `PLAYER_SWAP_HANDS`
- `PLAYER_DROP_ITEM`
- `PLAYER_PICKUP_ITEM`
- `PLAYER_CONSUME`
- `PLAYER_BUCKET_EMPTY`
- `PLAYER_BUCKET_FILL`
- `PLAYER_FISH`
- `PLAYER_SHEAR`
- `PLAYER_BED_ENTER`
- `PLAYER_BED_LEAVE`
- `PLAYER_GAME_MODE_CHANGE`
- `PLAYER_LEVEL_CHANGE`
- `PLAYER_EXP_CHANGE`
- `PLAYER_FOOD_CHANGE`
- `PLAYER_ITEM_HELD`
- `PLAYER_ITEM_BREAK`
- `PLAYER_ITEM_DAMAGE`
- `PLAYER_VELOCITY`
- `PLAYER_PORTAL`

### Entity Triggers

- `ENTITY_DAMAGE`
- `ENTITY_DAMAGE_BY_ENTITY`
- `ENTITY_DEATH`
- `ENTITY_TARGET`
- `ENTITY_SPAWN`
- `ENTITY_TAME`
- `ENTITY_BREED`
- `ENTITY_EXPLODE`
- `ENTITY_TELEPORT`
- `ENTITY_MOUNT`
- `ENTITY_DISMOUNT`
- `ENTITY_POTION_EFFECT`
- `ENTITY_REGAIN_HEALTH`
- `ENTITY_RESURRECT`
- `ENTITY_COMBUST`
- `ENTITY_PORTAL_ENTER`
- `ENTITY_SHOOT_BOW`
- `PROJECTILE_HIT`
- `PROJECTILE_LAUNCH`

### Block Triggers

- `BLOCK_BREAK`
- `BLOCK_PLACE`
- `BLOCK_DAMAGE`
- `BLOCK_BURN`
- `BLOCK_EXPLODE`
- `BLOCK_FADE`
- `BLOCK_FORM`
- `BLOCK_GROW`
- `BLOCK_IGNITE`
- `BLOCK_SPREAD`

### Inventory Triggers

- `INVENTORY_CLICK`
- `INVENTORY_OPEN`
- `INVENTORY_CLOSE`
- `INVENTORY_DRAG`
- `CRAFT_ITEM`
- `BREW`
- `FURNACE_SMELT`
- `ENCHANT_ITEM`

### Vehicle Triggers

- `VEHICLE_ENTER`
- `VEHICLE_EXIT`
- `VEHICLE_DAMAGE`
- `VEHICLE_DESTROY`

### World/Weather Triggers

- `WEATHER_CHANGE`
- `CHUNK_LOAD`

### Combat/Projectile Triggers

- `ENTITY_SHOOT_BOW`
- `PROJECTILE_HIT`
- `PROJECTILE_LAUNCH`

> [!NOTE]
> Some triggers do not have a direct player context (e.g., `BREW`, `BLOCK_EXPLODE`). These are still listed for
> completeness, but they made not be fully functional as of now.

## Actions

Actions execute **in the order listed**. All text fields support color codes (`&c`, `&7`, etc.) and PlaceholderAPI
placeholders (if installed).

### Damage / Healing

```yaml
- damage: 2.0     # Deals 2 damage (1 heart)
- damage: -1.0    # Negative damage = healing (0.5 hearts)
- heal: 4.0       # Explicit healing
```

> [!NOTE]
> When you use the `damage` action, the player automatically hears the hurt sound. You do **NOT** need to add a separate
> sound action.

### Messages

```yaml
- message: "&cYou are burning!"
- actionbar: "&e+2 XP"
- actionbar: "&e+2 XP[200]"                           # Duration[ticks]
- actionbar: "&e+2 XP[0,200,0]"                       # FadeIn,Duration,FadeOut[ticks]
- title: "&4Danger!|&7You are exposed"                # Title|Subtitle
- title: "&4Danger!|&7You are exposed[70]"            # Title|Subtitle[Duration]
- title: "&4Danger!|&7You are exposed[10,70,20]"      # Title|Subtitle[FadeIn,Duration,FadeOut]
```

> [!NOTE]
> **Actionbar Duration**: Duration is specified in square brackets (in ticks, 20 ticks = 1 second).
> - `actionbar: "message[100]"` - Shows for 100 ticks (5 seconds)
> - `actionbar: "message[0,100,0]"` - Fade in 0, show 100, fade out 0
> - `actionbar: "message[10,100,10]"` - Fade in 10, show 100, fade out 10 (smooth effect)
>
> **Title Duration**: Titles support the same format.
> - `title: "title|subtitle[150]"` - Shows for 150 ticks (7.5 seconds)
> - `title: "title|subtitle[10,70,20]"` - Fade in 10, show 70, fade out 20 ticks (default-like behavior)
>
> When only one duration is specified (legacy format), it applies to the "show" duration with default fade times.
> Using square brackets allows messages to contain colons (`:`) without conflicting with syntax.

#### Fade Format Examples

The fade format `[fadeIn,duration,fadeOut]` creates smooth visual transitions:

<details>
<summary>Fade Times</summary>

- **FadeIn**: Ticks for message to fade in (0 = instant appear)
- **Duration**: Ticks message stays visible
- **FadeOut**: Ticks for message to fade out (0 = instant disappear)

Example: `[10,100,10]` = 0.5s in + 5s display + 0.5s out = 6 seconds total

</details>

**Example Fade Patterns:**

```yaml
- actionbar: "&cDanger![0,50,0]" # Instant, no fading
- actionbar: "&cWarning![10,60,10]" # Short fade
- actionbar: "&eNotification[5,80,5]" # Very short fade
- actionbar: "&7Equipped[0,40,10]" # Instant appear, fade disappear
- title: "&4DEATH|&cYou have fallen[10,70,20]"
- title: "&bWELCOME|&eServer loaded[5,100,10]"
```

### Sounds

```yaml
- sound: ENTITY_PLAYER_HIT           # Default volume/pitch (1.0 each)
- sound: ENTITY_PLAYER_HIT:0.5:1.2  # Sound:Volume:Pitch
```

> [!WARNING]
> **Do NOT add sound actions to damage events!** When you use a `damage` action, the player automatically takes damage
> and hears the appropriate hurt sound. Adding an extra sound action is redundant and will cause double sounds.

### Commands

```yaml
- run_player_command: "heal"
- run_server_command: "give %player% diamond 1"
```

### Teleport

```yaml
- teleport: "world:100:64:200"          # world:x:y:z
- teleport: "world:100:64:200:45:90"    # world:x:y:z:yaw:pitch
```

### Potions

```yaml
- potion: SPEED:1:200        # Effect:Amplifier:Duration (ticks)
- potion: NIGHT_VISION:0:600 # 30 seconds
```

### Particles

Spawns particle effects at the player's location.

**Format Options:**

```yaml
# Basic format - just count
- particle: FLAME:10                          # Particle:Count

# With offsets (randomization on each axis)
- particle: FLAME:10:0.5:0.5:0.5             # Particle:Count:OffsetX:OffsetY:OffsetZ
- particle: FLAME:10:0.5:0.5:0.5             # Particle:Count:OffsetX:OffsetY:OffsetZ

# With offsets and extra (speed/data)
- particle: FLAME:10:0.5:0.5:0.5:0.1         # Particle:Count:OffsetX:OffsetY:OffsetZ:Extra

# With offsets, extra, and force (render regardless of settings)
- particle: FLAME:10:0.5:0.5:0.5:0.1:true    # Particle:Count:OffsetX:OffsetY:OffsetZ:Extra:Force
```

**Parameters:**

- **Count**: Number of particles to spawn
- **Offset X/Y/Z**: Maximum random offset on each axis (0 = no randomization)
- **Extra**: Extra data (usually particle speed, default: 0)
- **Force**: Force render even if player has particles disabled (default: false)

**Examples:**

```yaml
- particle: EXPLOSION:5
- particle: FLAME:20:1.0:1.0:1.0
- particle: SOUL:15:0.3:0.3:0.3:0.2
- particle: DRAGON_BREATH:30:2.0:1.0:2.0:0.05:true
- particle: HEART:8:0.1:0.1:0.1
- particle: ENCHANTED_HIT:25:2.0:2.0:2.0:0.3
```

> [!TIP]
> **Offset Usage**: Higher offset values (1.0-3.0) create wider particle spreads, while lower values (0.1-0.5) keep
> particles clustered.
>
> **Extra/Speed**: Controls particle velocity. Try values between 0.01-0.5 for most particles.

All particle types can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).

### Race Experience & Levels

Manage player race progression through experience and level systems. These actions only work if level settings are
enabled in the main config.

#### Add Experience

```yaml
- add_race_exp: 100           # Grant 100 experience points
- add_race_exp: 50            # Smaller reward for minor achievements
```

#### Remove Experience

```yaml
- remove_race_exp: 25         # Remove 25 experience points (penalty)
- remove_race_exp: 100        # Larger penalty
```

#### Add Race Levels

```yaml
- add_race_level: 1           # Gain 1 level
- add_race_level: 5           # Bulk level gain (use cautiously)
```

#### Remove Race Levels

```yaml
- remove_race_level: 1        # Lose 1 level (penalty)
- remove_race_level: 2        # Lose 2 levels
```

**Example Usage:**

```yaml
events:
  BOSS_VICTORY:
    trigger: ENTITY_DEATH
    conditions:
      - DAMAGER_TYPE:PLAYER
    actions:
      - add_race_exp: 500
      - title: "&6Victory!|&eExperience gained![10,70,20]"
      - sound: ENTITY_PLAYER_LEVELUP:1.0:1.5
      - particle: FIREWORK:30:2.0:2.0:2.0

  MAJOR_FAILURE:
    trigger: PLAYER_DEATH
    conditions:
      - HAS_RACE:VAMPIRE
    actions:
      - remove_race_exp: 100
      - message: "&c&l✗ You lost 100 experience!"
      - actionbar: "&cCareless... very careless[80]"

  LEVEL_UP_CELEBRATION:
    trigger: RACE_LEVEL_UP     # Fires when player's race level increases
    conditions:
      - RACE_LEVEL:10           # Only when reaching level 10
    actions:
      - title: "&b✦ MILESTONE ✦|&bYou reached level 10![10,70,20]"
      - sound: ENTITY_ENDER_DRAGON_GROWL:1.0:1.0
      - particle: DRAGON_BREATH:50:2.0:2.0:2.0:0.1:true
      - run_server_command: "give %player% diamond 10"

  LEVEL_DOWN_PENALTY:
    trigger: RACE_LEVEL_DOWN   # Fires when player's race level decreases
    actions:
      - message: "&c&l✗ You lost a race level!"
      - title: "&c&lLEVEL DOWN|&cYour power diminishes...[10,70,20]"
      - sound: ENTITY_WITHER_DEATH:1.0:0.5
```

> [!NOTE]
> - These actions require level settings to be enabled in the main configuration.

### Special Abilities

#### Sculk Sneak

Prevents the player from triggering sculk sensors for a specified duration.

```yaml
- sculk_sneak: 60           # Duration in seconds (prevents sculk sensor activation)
- sculk_sneak: 300          # 5 minutes of sculk immunity
```

**Example Usage:**

```yaml
events:
  DEEP_DARK_STEALTH:
    trigger: PER_SECOND
    conditions:
      - IN_BIOME:DEEP_DARK
    actions:
      - sculk_sneak: 2      # Refresh every second with 2-second duration
      - actionbar: "&8Sneaking through the darkness[40]"
```

#### Monster Ignore

Makes monsters ignore the player for a specified duration. Supports two modes:

- **ATTACKED** - Monsters ignore the player unless the player attacks them
- **NEVER** - Monsters never aggro the player, even if attacked

```yaml
- monster_ignore: ATTACKED:60    # Mode:Duration (seconds)
- monster_ignore: NEVER:120      # Never aggro for 2 minutes
```

**Example Usage:**

```yaml
events:
  NIGHT_INVISIBILITY:
    trigger: PER_SECOND
    conditions:
      all-of:
        - none-of:
            - IS_IN_SUNLIGHT
    actions:
      - monster_ignore: ATTACKED:2   # Refresh every second
      - actionbar: "&8Monsters sense your presence only if you attack[40]"

  MASTER_STEALTH:
    trigger: PER_SECOND
    conditions:
      - HAS_POTION:INVISIBILITY
    actions:
      - monster_ignore: NEVER:2      # Complete invisibility to monsters
      - sculk_sneak: 2               # Also prevent sculk sensors
      - actionbar: "&7In complete stealth[40]"
```

> [!NOTE]
> All text in actions (messages, commands, titles, actionbars) support **color codes** and **PlaceholderAPI**
> placeholders.

## Custom Mechanics

> [!IMPORTANT]
> Custom mechanics (like reverse water breathing potions) are configured in the `mechanics/` folder. These provide
> special abilities that can be referenced in race events.

### Reverse Water Breathing

Location: `mechanics/reverse-water-breathing.yml`

This mechanic allows water-based races to survive outside water temporarily by drinking a custom potion.

**Configuration:**

```yaml
potion:
  enabled: true
  display-name: "&bEssence of the Tides"
  lore:
    - "&7Allows breathing outside water"
    - "&7for a limited time."

  recipe:
    enabled: true
    ingredients:
      - WATER_BOTTLE    # Base item (must be first)
      - KELP            # Brewing ingredient 1
      - SEAGRASS        # Brewing ingredient 2

  effect:
    duration: 300       # Duration in seconds
    potion-effect:
      type: "LUCK"      # Visual potion effect (optional)
      amplifier: 0      # Effect level
```

**How to Use in Your Race:**

Add this to your race's `events:` section to check for the reverse water breathing effect:

```yaml
events:
  enabled: true

  OUT_OF_WATER_DAMAGE:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_OUT_OF_WATER
        - none-of:
            - HAS_METADATA:racesofthana-reverse_water_breathing
            - HAS_POTION:WATER_BREATHING
            - IN_MOISTURE
            - IN_HUMIDITY
            - WEATHER:RAINING
    actions:
      - damage: 1.0
      - actionbar: "&cYou need water![20]"
```

**How It Works:**

1. Players brew: Water Bottle + Kelp + Seagrass = Essence of the Tides
2. Drinking the potion grants the `racesofthana-reverse_water_breathing` metadata for 5 minutes
3. While active, the `OUT_OF_WATER_DAMAGE` event won't trigger

## Testing Conditions

Use the `/races debug mechanic <condition> [player]` command to test conditions:

```
/races debug mechanic IS_OUTSIDE
/races debug mechanic HAS_POTION:NIGHT_VISION:2
/races debug mechanic HOLDING_ITEM:TORCH
```

This is useful for testing condition configurations before adding them to race files.

## Best Practices

> [!TIP]
> **Logical Organization**
> - Use `all-of` for requirements that must ALL be true
> - Use `any-of` when ANY requirement is sufficient
> - Use `none-of` to exclude certain situations
> - Nest operators for complex logic

> [!TIP]
> **Debugging**
> - Use `/races debug mechanic <condition>` to test individual conditions
> - Check console for condition evaluation logs
> - Start simple and add complexity gradually

> [!WARNING]
> **Case Sensitivity**
> - Condition names are case-insensitive (`IN_WATER` = `in_water`)
> - Material names MUST be uppercase (`TORCH`, not `torch`)
> - Biome names MUST be uppercase (`DESERT`, not `desert`)
> - Permission nodes are case-sensitive

## Complete Race Examples

Below are comprehensive examples organized by complexity level.

### Beginner Examples

Simple events with basic conditions and one or two actions.

<details>
<summary>?? Simple Water Healing</summary>

A basic race that heals when in water.

```yaml
display-name: '&bDolphin'
token-cost: 1

events:
  enabled: true

  # Heals when in water
  WATER_HEALING:
    trigger: PER_SECOND
    conditions:
      - IN_WATER  # Single condition
    actions:
      - heal: 1.0

attributes:
  enabled: true
  permanent:
    - SWIM_SPEED: 1.5

potions:
  enabled: true
  permanent:
    - WATER_BREATHING:0
```

</details>

<details>
<summary>🔥 Basic Lava Damage</summary>

Races that take damage in lava.

```yaml
display-name: '&cSylva'
token-cost: 1

events:
  enabled: true

  # Takes damage in lava
  LAVA_DAMAGE:
    trigger: PER_SECOND
    conditions:
      - IN_LAVA
    actions:
      - damage: 3.0
      - actionbar: "&c&l🔥 &cYou're burning!"

attributes:
  enabled: true
  permanent:
    - FIRE_RESISTANCE: 1.0
```

</details>

<details>
<summary>🌙 Night Vision Toggle</summary>

Grants permanent night vision on join. No triggers are needed for always-on effects.

```yaml
display-name: '&8Shadowborn'
token-cost: 1

events:
  enabled: true

  # Grant night vision on join
  NIGHTVISION_GRANT:
    trigger: PLAYER_JOIN
    conditions:
      - NONE  # No conditions, always happens
    actions:
      - potion: NIGHT_VISION:0:999999

attributes:
  enabled: true
  permanent:
    - GENERIC_SCALE_MODIFIER: -0.1
```

</details>

### Intermediate Examples

<details>
<summary>☀️ Vampire with Protections</summary>

Vampires burn in sunlight unless protected by armor or potions.

```yaml
display-name: '&4&lVampire'
token-cost: 3

events:
  enabled: true

  # Sunlight damage - burns unless protected
  SUNLIGHT_BURN:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE
        - none-of: # NOT any of these
            - WEARING_ITEM:DIAMOND_HELMET
            - WEARING_ITEM:IRON_HELMET
            - WEARING_ITEM:NETHERITE_HELMET
            - HAS_POTION:FIRE_RESISTANCE
    actions:
      - damage: 2.0
      - actionbar: "&c☀ You're burning in the sunlight![5,10,5]"
      - particle: FLAME:3

  # Night regeneration - heal in darkness
  NIGHT_REGENERATION:
    trigger: PER_SECOND
    conditions:
      all-of:
        - WEATHER:RAINING
        - none-of:
            - IS_IN_SUNLIGHT
    actions:
      - heal: 0.5
      - particle: CRIMSON_SPORE:5

  # Blood feast - heal on kill
  BLOOD_FEAST:
    trigger: ENTITY_DEATH
    conditions:
      - NONE
    actions:
      - heal: 4.0
      - message: "&cYou feast on the blood!"

attributes:
  enabled: true
  permanent:
    - GENERIC_MOVEMENT_SPEED_MODIFIER: 0.03
    - GENERIC_ATTACK_DAMAGE_MODIFIER: 2

potions:
  enabled: true
  permanent:
    - NIGHT_VISION:0
```

</details>

<details>
<summary>🌊 Water Race with Dehydration</summary>

Takes damage when out of water, unless they have reverse water breathing potion active.

```yaml
display-name: '&b&lMerfolk'
token-cost: 2

events:
  enabled: true

  # Takes damage out of water
  DEHYDRATION:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_OUT_OF_WATER
        - none-of:
            - HAS_METADATA:racesofthana-reverse_water_breathing
            - HAS_POTION:WATER_BREATHING
            - IN_MOISTURE
            - IN_HUMIDITY
            - WEATHER:RAINING
    actions:
      - damage: 1.0
      - actionbar: "&c&l⚠ &cYou're drying out![5,10,5]"
      - potion: SLOWNESS:1:40

  # Water regeneration and speed
  WATER_MOBILITY:
    trigger: PER_SECOND
    conditions:
      - IN_WATER
    actions:
      - heal: 0.5
      - potion: DOLPHINS_GRACE:0:20
      - particle: WATER_DROP:5

  # Rain healing (not in water, but it's raining)
  RAIN_COMFORT:
    trigger: PER_SECOND
    conditions:
      all-of:
        - WEATHER:RAINING
        - IS_OUTSIDE
        - IS_OUT_OF_WATER
    actions:
      - heal: 0.2
      - actionbar: "&b&l☂ &bThe rain refreshes you[5,10,5]"

attributes:
  enabled: true
  permanent:
    - SWIM_SPEED: 1.5
    - GENERIC_MAX_HEALTH_MODIFIER: 4

potions:
  enabled: true
  permanent:
    - WATER_BREATHING:0
```

</details>

<details>
<summary>🕯️ Light Dependency Race</summary>

This race needs light sources to survive and takes damage in darkness.

```yaml
display-name: '&e&lSun Dweller'
token-cost: 2

events:
  enabled: true

  # Darkness damage - hurt in dark areas
  DARKNESS_FEAR:
    trigger: PER_SECOND
    conditions:
      all-of:
        - none-of:
            - IS_IN_SUNLIGHT
            - HOLDING_ITEM:TORCH
            - HOLDING_ITEM:LANTERN
            - HOLDING_ITEM:SOUL_LANTERN
            - HAS_POTION:NIGHT_VISION
            - IN_BLOCK:GLOWSTONE
            - IN_BLOCK:SEA_LANTERN
    actions:
      - damage: 1.5
      - actionbar: "&8&l● &7The darkness terrifies you![5,10,5]"
      - potion: BLINDNESS:0:40
      - potion: SLOWNESS:0:40

  # Sunlight comfort - heal in sunlight
  SUNLIGHT_COMFORT:
    trigger: PER_SECOND
    conditions:
      - IS_IN_SUNLIGHT
    actions:
      - heal: 0.3
      - particle: END_ROD:1

  # Cave panic
  CAVE_PANIC:
    trigger: PLAYER_MOVE
    conditions:
      all-of:
        - BELOW_Y:50
        - none-of:
            - HOLDING_ITEM:TORCH
    actions:
      - actionbar: "&8You feel the darkness closing in..."
      - sound: AMBIENT_CAVE:0.5:1.0

attributes:
  enabled: true
  permanent:
    - GENERIC_MAX_HEALTH_MODIFIER: -4
  day:
    - GENERIC_MOVEMENT_SPEED_MODIFIER: 0.05

potions:
  enabled: true
  day:
    - REGENERATION:0
```

</details>

### Advanced Examples

<details>
<summary>🐉 Dragon with Altitude & Elements</summary>

A dragon that gains power at high altitude, absorbs fire, and takes water damage. Includes complex nested conditions.

```yaml
display-name: '&c&lDragon'
token-cost: 5

events:
  enabled: true

  # Fire immunity healing
  FIRE_ABSORPTION:
    trigger: PER_SECOND
    conditions:
      any-of:
        - IN_LAVA
        - IN_BLOCK:FIRE
    actions:
      - heal: 1.0
      - particle: FLAME:10
      - actionbar: "&6&l🔥 &eThe flames empower you!"

  # Water weakness - multiple damage sources
  WATER_WEAKNESS:
    trigger: PER_SECOND
    conditions:
      any-of:
        - IN_WATER
        - IN_MOISTURE
        - WEATHER:RAINING
    actions:
      - damage: 2.0
      - actionbar: "&9&l⚠ &bWater weakens your flames![5,10,5]"
      - potion: WEAKNESS:1:40
      - particle: WATER_SPLASH:20

  # Soaring flight boost at high altitude
  SOARING:
    trigger: PLAYER_MOVE
    conditions:
      all-of:
        - ABOVE_Y:100
        - PLAYER_FLIGHT
    actions:
      - potion: SPEED:1:20
      - particle: DRAGON_BREATH:3

  # Altitude sickness at high altitude
  ALTITUDE_SICKNESS:
    trigger: PER_SECOND
    conditions:
      all-of:
        - ABOVE_Y:100
        - IS_OUTSIDE
        - none-of:
            - IN_BIOME:MOUNTAIN
            - IN_BIOME:WINDSWEPT_HILLS
    actions:
      - damage: 0.5
      - potion: NAUSEA:0:40
      - actionbar: "&e&l⚠ &7The height makes you dizzy![5,10,5]"

  # Roar on kill
  VICTORY_ROAR:
    trigger: ENTITY_DEATH
    conditions:
      - NONE
    actions:
      - sound: ENTITY_ENDER_DRAGON_GROWL:1.0:1.0
      - message: "&c&l[Dragon] &6You have slain your prey!"
      - run_server_command: "effect give %player% strength 10 1"

attributes:
  enabled: true
  permanent:
    - GENERIC_SCALE_MODIFIER: 0.2
    - GENERIC_MAX_HEALTH_MODIFIER: 10
    - GENERIC_ATTACK_DAMAGE_MODIFIER: 4
    - GENERIC_KNOCKBACK_RESISTANCE_MODIFIER: 0.5

potions:
  enabled: true
  permanent:
    - FIRE_RESISTANCE:0
```

</details>

<details>
<summary>⚗️ Alchemist with Potion Levels</summary>

Complex race with conditions that check potion amplifier levels and duration.

```yaml
display-name: '&5&lAlchemist'
token-cost: 4

events:
  enabled: true

  # Amplified power when under specific effects
  POTENCY_ENHANCEMENT:
    trigger: PER_SECOND
    conditions:
      all-of:
        - any-of:
            - HAS_POTION:STRENGTH:2  # Level 3+ (amplifier 2+)
            - HAS_POTION:SPEED:2
        - none-of:
            - HAS_POTION:POISON  # Poison cancels it
    actions:
      - heal: 0.5
      - potion: RESISTANCE:0:40
      - actionbar: "&5&l⚗ &dYour enchanted blood flows through you![5,10,5]"

  # Danger warning when potion is running low
  POTION_EXPIRING:
    trigger: PER_SECOND
    conditions:
      all-of:
        - any-of:
            - HAS_POTION:STRENGTH:>0:<100   # Has strength with <100 ticks left
            - HAS_POTION:SPEED:>0:<100
        - IS_OUTSIDE
    actions:
      - actionbar: "&e&l⚠ &eYour potion is fading...[5,10,5]"

  # Bonus when fully buffed
  FULLY_BUFFED:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - HAS_POTION:STRENGTH:2:>200      # Strength III with 200+ ticks
        - HAS_POTION:SPEED:1:>200         # Speed II with 200+ ticks
        - HAS_POTION:RESISTANCE:0:>200    # Resistance I with 200+ ticks
    actions:
      - run_server_command: "effect give %player% strength 5 3"
      - message: "&5&l[Alchemist] &dYour alchemy peaks!"
      - particle: DRAGON_BREATH:20

  # Weakness when poorly prepared
  UNPREPARED:
    trigger: PER_SECOND
    conditions:
      all-of:
        - none-of:
            - HAS_POTION:STRENGTH
            - HAS_POTION:SPEED
            - HAS_POTION:RESISTANCE
    actions:
      - potion: SLOWNESS:0:40
      - potion: WEAKNESS:0:40
      - actionbar: "&8&l⬇ &7You lack alchemical power...[5,10,5]"

attributes:
  enabled: true
  permanent:
    - GENERIC_ATTACK_DAMAGE_MODIFIER: 1
```

</details>

<details>
<summary>🌄 Underground Dweller with Environmental Bonuses</summary>

A sophisticated cave-dweller that gains bonuses/penalties based on depth, biome, and surrounding blocks.

```yaml
display-name: '&8&lDwarf'
token-cost: 3

events:
  enabled: true

  # Deep mine comfort and mining speed
  DEEP_MINE_COMFORT:
    trigger: PER_SECOND
    conditions:
      all-of:
        - BELOW_Y:30
        - none-of:
            - IN_LAVA
            - IN_WATER
        - any-of:
            - IN_BIOME:DEEP_DARK
            - IN_BIOME:DRIPSTONE_CAVES
            - IN_BIOME:LUSH_CAVES
    actions:
      - heal: 0.3
      - potion: HASTE:1:40
      - particle: CRIT:3
      - actionbar: "&8&l◆ &7The stone fortifies you[5,10,5]"

  # Mining boost only during work
  MINING_EXPERTISE:
    trigger: BLOCK_BREAK
    conditions:
      all-of:
        - BELOW_Y:60
        - none-of:
            - IN_LAVA
    actions:
      - potion: HASTE:2:200
      - sound: BLOCK_STONE_BREAK:0.5:1.2
      - message: "&8Your mining expertise kicks in!"

  # Altitude sickness at high altitude
  ALTITUDE_SICKNESS:
    trigger: PER_SECOND
    conditions:
      all-of:
        - ABOVE_Y:100
        - IS_OUTSIDE
        - none-of:
            - IN_BIOME:MOUNTAIN
            - IN_BIOME:WINDSWEPT_HILLS
    actions:
      - damage: 0.3
      - potion: NAUSEA:0:40
      - potion: SLOWNESS:1:40
      - actionbar: "&e&l⚠ &7The height makes you dizzy![5,10,5]"

  # Sunlight weakness but not at peak
  SUNLIGHT_AVERSION:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE
        - none-of:
            - ABOVE_Y:150  # Exception: peaks are okay
            - WEARING_ITEM:DIAMOND_HELMET
    actions:
      - damage: 0.3
      - potion: WEAKNESS:0:40
      - potion: SLOWNESS:0:40
      - actionbar: "&e&l☀ &7The sun weakens you[5,10,5]"

  # Underground detection passive
  ORE_SENSE:
    trigger: PLAYER_MOVE
    conditions:
      all-of:
        - BELOW_Y:40
        - IN_BIOME:DEEP_DARK
    actions:
      - actionbar: "&8&l◆ &7You sense precious ores nearby...[5,10,5]"

attributes:
  enabled: true
  permanent:
    - GENERIC_SCALE_MODIFIER: -0.1
    - GENERIC_KNOCKBACK_RESISTANCE_MODIFIER: 0.3
  day:
    - GENERIC_MAX_HEALTH_MODIFIER: -2  # Weaker in daylight

potions:
  enabled: true
  permanent:
    - NIGHT_VISION:0
```

</details>

<details>
<summary>🌑 Deep Dark Warden with Stealth Abilities</summary>

A guardian of the Deep Dark biome with sculk stealth and monster manipulation abilities.

```yaml
display-name: '&8&lDeep Dark Warden'
token-cost: 4

events:
  enabled: true

  # Sculk stealth - avoid triggering sensors in Deep Dark
  SCULK_STEALTH:
    trigger: PER_SECOND
    conditions:
      - IN_BIOME:DEEP_DARK
    actions:
      - sculk_sneak: 2              # Prevents sculk sensor activation
      - monster_ignore: ATTACKED:2   # Monsters ignore unless attacked
      - actionbar: "&8&l◆ &7You move silently through the darkness...[5,10,5]"
      - particle: SCULK_SOUL:2

  # Perfect stealth when sneaking
  SHADOW_MERGE:
    trigger: PER_SECOND
    conditions:
      all-of:
        - PLAYER_SNEAK
        - IN_BIOME:DEEP_DARK
        - BELOW_Y:0
    actions:
      - sculk_sneak: 2
      - monster_ignore: NEVER:2      # Complete invisibility to monsters
      - potion: INVISIBILITY:0:40
      - actionbar: "&5&l● &dYou are one with the darkness[5,10,5]"
      - particle: PORTAL:3

  # Disadvantage in sunlight
  LIGHT_WEAKNESS:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE
    actions:
      - damage: 1.0
      - potion: SLOWNESS:1:40
      - potion: WEAKNESS:0:40
      - actionbar: "&e&l☀ &7The light overwhelms you![5,10,5]"

  # Bonus when deep underground
  DEEP_EMPOWERMENT:
    trigger: PER_SECOND
    conditions:
      all-of:
        - BELOW_Y:-20
        - none-of:
            - IS_IN_SUNLIGHT
    actions:
      - heal: 0.5
      - potion: NIGHT_VISION:0:100
      - potion: RESISTANCE:0:40

  # Sculk interaction bonus
  SCULK_HARVEST:
    trigger: BLOCK_BREAK
    conditions:
      any-of:
        - BROKEN_BLOCK:SCULK
        - BROKEN_BLOCK:SCULK_VEIN
        - BROKEN_BLOCK:SCULK_CATALYST
    actions:
      - heal: 2.0
      - message: "&8&l[◆] &7You absorb the sculk's energy..."
      - particle: SCULK_CHARGE:10

attributes:
  enabled: true
  permanent:
    - GENERIC_SCALE_MODIFIER: 0.1
    - GENERIC_KNOCKBACK_RESISTANCE_MODIFIER: 0.4
  day:
    - GENERIC_MAX_HEALTH_MODIFIER: -4    # Very weak in daylight

potions:
  enabled: true
  permanent:
    - NIGHT_VISION:0
```

</details>

### Expert Examples

Meta-game mechanics, multi-system interactions, and sophisticated game design patterns.

<details>
<summary>🌙 Shadow Assassin with Stealth Mechanics</summary>

Advanced stealth race with invisibility bonuses and damage multipliers based on conditions.

```yaml
display-name: '&5&lShadow Assassin'
token-cost: 4

events:
  enabled: true

  # Shadow empowerment - full stealth mode
  SHADOW_EMPOWERMENT:
    trigger: PER_SECOND
    conditions:
      all-of:
        - PLAYER_SNEAK
        - none-of:
            - IS_IN_SUNLIGHT
        - any-of:
            - BELOW_Y:50
            - IN_BIOME:DARK_FOREST
            - IN_BIOME:DEEP_DARK
            - WEATHER:RAINING
    actions:
      - potion: INVISIBILITY:0:40
      - potion: SPEED:1:40
      - particle: PORTAL:5
      - actionbar: "&5&l◆ &dYou meld with the shadows...[5,10,5]"

  # Light sensitivity - weakened in bright areas
  LIGHT_SENSITIVITY:
    trigger: PER_SECOND
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE
        - none-of:
            - WEARING_ITEM:DIAMOND_HELMET
    actions:
      - damage: 0.5
      - potion: SLOWNESS:0:40
      - potion: BLINDNESS:0:20
      - actionbar: "&e&l☀ &7The light blinds you![5,10,5]"

  # Perfect assassination - high damage on sneak attack
  PERFECT_ASSASSINATION:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - PLAYER_SNEAK
        - HAS_POTION:INVISIBILITY
        - any-of:
            - BELOW_Y:50
            - WEATHER:RAINING
            - none-of:
                - IS_IN_SUNLIGHT
    actions:
      - run_server_command: "effect give %player% strength 3 2"
      - run_server_command: "effect give %player% speed 3 1"
      - sound: ENTITY_PLAYER_ATTACK_CRIT:1.0:0.8
      - title: "&5&lCRITICAL|&dAssassination successful![5,10,5]"

  # Risky attack - exposed in daylight
  RISKY_ATTACK:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - IS_IN_SUNLIGHT
        - IS_OUTSIDE
    actions:
      - potion: WEAKNESS:1:100
      - actionbar: "&e&l⚠ &eYou're exposed![5,120,5]"

  # Night vision permanent
  SHADOW_SIGHT:
    trigger: PLAYER_JOIN
    conditions:
      - NONE
    actions:
      - potion: NIGHT_VISION:0:999999
      - message: "&5&l[Shadow Assassin] &dYou see through the darkness..."

attributes:
  enabled: true
  permanent:
    - GENERIC_MOVEMENT_SPEED_MODIFIER: 0.02
    - GENERIC_ATTACK_DAMAGE_MODIFIER: 1.5
    - GENERIC_MAX_HEALTH_MODIFIER: -2  # Glass cannon
```

</details>

<details>
<summary>🔮 Mage with Spell-like Events</summary>

A mage race that mimics spellcasting with cooldown management, mana (potions), and spell effects.

```yaml
display-name: '&b&lArcane Mage'
token-cost: 5

events:
  enabled: true

  # Mana pool - regenerate when idle
  MANA_REGENERATION:
    trigger: PER_SECOND
    conditions:
      all-of:
        - HAS_POTION:LUCK  # Using LUCK as mana pool indicator
        - none-of:
            - PLAYER_SPRINT
            - ENTITY_DAMAGE_BY_ENTITY
    actions:
      - potion: LUCK:0:100
      - particle: END_ROD:2

  # Spell cast - consume mana, gain power
  SPELL_CAST:
    trigger: PLAYER_INTERACT
    conditions:
      all-of:
        - HAS_POTION:LUCK:>0  # Has mana
        - HOLDING_ITEM:STICK  # Using stick as spellbook
    actions:
      - run_server_command: "effect give %player% POWER 5 1"
      - particle: DRAGON_BREATH:20
      - sound: ENTITY_ENDER_DRAGON_GROWL:0.5:1.5
      - title: "&b&lSpell Cast|&dMana consumed[60]"

  # Overload - too much ambient magic
  MANA_OVERLOAD:
    trigger: PER_SECOND
    conditions:
      all-of:
        - HAS_POTION:STRENGTH:2:>200  # Power III with long duration
        - HAS_POTION:SPEED:2:>200
        - HAS_POTION:REGENERATION:>0
    actions:
      - damage: 1.0
      - potion: NAUSEA:0:40
      - actionbar: "&c&l⚡ &cMagic overwhelms you![100]"

  # Combat advantage - empowered when mana is high
  ARCANE_EMPOWERMENT:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - HAS_POTION:LUCK:>0
        - HAS_POTION:STRENGTH:1  # Any strength effect
    actions:
      - run_server_command: "effect give %player% strength 5 2"
      - particle: PORTAL:15

  # Mana drain from combat
  COMBAT_EXHAUSTION:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      - NONE  # Always applies on attack
    actions:
      - potion: SLOWNESS:0:20
      - potion: BLINDNESS:0:10
      - actionbar: "&8Combat exhausts your mana[50]"

  # Arcane feedback - constant ambient effect
  ARCANE_AURA:
    trigger: PER_TICK
    conditions:
      all-of:
        - HOLDING_ITEM:STICK
    actions:
      - particle: ENCHANTED_HIT:3

  # Low mana warning
  MANA_LOW:
    trigger: PER_SECOND
    conditions:
      all-of:
        - HAS_POTION:LUCK:>0:<50  # Has mana but less than 50 ticks
    actions:
      - actionbar: "&c&l⚠ &cLow mana![100]"

attributes:
  enabled: true
  permanent:
    - GENERIC_MAX_HEALTH_MODIFIER: -2
    - GENERIC_ATTACK_DAMAGE_MODIFIER: -1
```

</details>

## Advanced Examples with Event Parameter Conditions

These examples showcase the new Phase 1 event parameter conditions for sophisticated mechanics.

<details>
<summary>🩸 Blood Mage - Damage-Triggered Abilities</summary>

A mage that reacts to different types of damage with specialized counters.

```yaml
display-name: '&c&lBlood Mage'
token-cost: 5

events:
  enabled: true

  # Powerful counter-attack on heavy melee damage
  BLOOD_RECOVERY:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - DAMAGER_TYPE:PLAYER          # Damage from a player
        - DAMAGE_AMOUNT:>2.0           # More than 2 damage
        - REMAINING_HEALTH:>5.0        # Won't be lethal
    actions:
      - potion: STRENGTH:1:60
      - run_server_command: "effect give %player% regeneration 3 1"
      - particle: CRIMSON_SPORE:20:0.8:0.8:0.8:0.08

  # Overload protection on critical hits
  CRITICAL_RESILIENCE:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - HOLDING_ITEM:STICK
        - CRITICAL_HIT:true            # Only on critical hits
        - DAMAGE_AMOUNT:>1.0
    actions:
      - potion: RESISTANCE:0:40
      - actionbar: "&cCritical hit absorbed![5,10,5]"

  # Immediate retaliation on lethal damage
  LETHAL_RIPOSTE:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - IS_LETHAL:true               # Damage would be fatal
        - DAMAGER_TYPE:PLAYER
    actions:
      - damage: 1.0
      - actionbar: "&4&lDESPERATE STRIKE![5,10,5]"
```

</details>

<details>
<summary>🐺 Werewolf - Movement & Direction-Based Mechanics</summary>

A werewolf that gains bonuses when moving forward and is stronger when hunting.

```yaml
display-name: '&8Werewolf'
token-cost: 3

events:
  enabled: true

  # Sprint boost when charging forward
  CHARGING_ATTACK:
    trigger: PLAYER_MOVE
    conditions:
      all-of:
        - DIRECTION:FORWARD            # Moving forward
        - DISTANCE_TRAVELED:>0.5       # Moving significantly
        - ON_GROUND:true               # On solid ground
        - PLAYER_SPRINT                # Currently sprinting
    actions:
      - potion: SPEED:1:20
      - potion: STRENGTH:0:20
      - particle: CRIT:10:0.6:0.6:0.6:0.1

  # Detection penalty when moving backward
  RETREAT_WEAKNESS:
    trigger: PLAYER_MOVE
    conditions:
      all-of:
        - DIRECTION:BACKWARD           # Moving backward
        - DISTANCE_TRAVELED:>0.2
    actions:
      - potion: SLOWNESS:0:10
      - actionbar: "&7You flee in disarray...[5,10,5]"

  # Falling damage nullified with pounce damage
  POUNCE_ATTACK:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - DAMAGER_TYPE:PLAYER
        - CRITICAL_HIT:true            # Pouncing attack
        - DAMAGE_AMOUNT:>3.0           # Heavy impact
    actions:
      - run_server_command: "effect give %player% strength 5 2"
      - particle: ANGRY_VILLAGER:25:1.0:1.0:1.0:0.15
      - title: "&8&lPOUNCE|&cFeral attack![5,30,10]"
```

</details>

<details>
<summary>🛠️ Rock Golem - Block-Interaction Based Mechanics</summary>

A golem that gains power from rocky terrain and block interactions.

```yaml
display-name: '&7&lRock Golem'
token-cost: 4

events:
  enabled: true

  # Strength when standing on stone
  STONE_FOUNDATION:
    trigger: PLAYER_MOVE
    conditions:
      all-of:
        - TARGET_BLOCK_TYPE:STONE      # Standing on stone
        - any-of:
            - LAST_BLOCK_TYPE:DIRT
            - LAST_BLOCK_TYPE:GRASS
    actions:
      - potion: STRENGTH:1:40
      - potion: RESISTANCE:0:40
      - particle: BLOCK_CRACK:8:0.5:0.5:0.5:0.05

  # Vulnerability in water
  WATER_WEAKNESS:
    trigger: PLAYER_MOVE
    conditions:
      all-of:
        - IN_LIQUID:true               # In water or lava
        - DISTANCE_TRAVELED:>0.1
    actions:
      - damage: 0.5
      - potion: SLOWNESS:1:20
      - actionbar: "&bThe liquid weighs you down...[5,10,5]"

  # Altar activation on interaction
  ALTAR_RITUAL:
    trigger: PLAYER_INTERACT
    conditions:
      all-of:
        - INTERACT_ACTION:RIGHT_CLICK  # Right-click
        - BLOCK_CLICKED:REDSTONE_BLOCK # Redstone block
        - BLOCK_FACING:TOP             # Clicking top surface
    actions:
      - damage: 5.0
      - potion: STRENGTH:2:120
      - run_player_command: "say Ritual activated!"
      - particle: REDSTONE:50:2.0:2.0:2.0:0.2
```

</details>

<details>
<summary>⚡ Lightning Elemental - Damage Cause Reactions</summary>

An elemental that reacts specifically to electrical and fire damage.

```yaml
display-name: '&e&lLightning Elemental'
token-cost: 4

events:
  enabled: true

  # Absorb lightning and grow stronger
  LIGHTNING_ABSORPTION:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - DAMAGE_CAUSE:LIGHTNING       # Lightning damage
    actions:
      - damage: -1.0                   # Heal
      - potion: STRENGTH:1:100
      - particle: ELECTRIC_SPARK:30:1.0:1.0:1.0:0.2

  # Fire damage is normal damage
  FIRE_VULNERABILITY:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - DAMAGE_CAUSE:FIRE            # Fire damage
        - DAMAGE_AMOUNT:>2.0           # Significant damage
    actions:
      - potion: SLOWNESS:1:40
      - actionbar: "&c&lFire weakens your power![5,10,5]"

  # Suffocation triggers escape
  SUFFOCATION_ESCAPE:
    trigger: ENTITY_DAMAGE_BY_ENTITY
    conditions:
      all-of:
        - DAMAGE_CAUSE:SUFFOCATION     # Suffocation damage
    actions:
      - run_player_command: "effect give @s blindness 2 0"
      - run_player_command: "effect give @s speed 10 2"
      - actionbar: "&eEscaping the pressure...[5,10,5]"
```

</details>