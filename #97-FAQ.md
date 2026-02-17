## Troubleshooting & Tips

### Common Issues

#### ❌ "Event has no valid actions"

**Problem:** The event is not loading because actions are incorrectly formatted.

**Solution:** Make sure actions use the correct format:

```yaml
actions:
  - damage: 2.0          # ✅ Correct
  - actionbar: "Text"    # ✅ Correct

# ❌ Wrong formats:
actions:
  damage: 2.0            # Missing dash
            - "damage: 2.0"        # Quoted as string
```

#### ❌ Conditions not working

**Problem:** Player meets conditions but actions don't fire.

**Solution:** Check your logic gates:

- `all-of` - **ALL** conditions must be true
- `any-of` - **AT LEAST ONE** must be true
- `none-of` - **NONE** can be true

Use `/races debug mechanic <condition>` to test individual conditions.

#### ❌ Actionbar/Title not showing for the right duration

**Problem:** Duration syntax is wrong or missing.

**Solution:** Use square brackets `[ticks]`:

```yaml
- actionbar: "Message[100]"              # ✅ Shows for 100 ticks (5 sec)
- title: "Title|Subtitle[140]"           # ✅ Shows for 140 ticks (7 sec)
- actionbar: "Message:100"               # ❌ Wrong - colon doesn't work
```

#### ❌ Sounds playing twice on damage

**Problem:** You're adding a sound action when using damage.

**Solution:** Remove the sound action - `damage` automatically plays the hurt sound:

```yaml
# ❌ Wrong - double sound
actions:
  - damage: 2.0
  - sound: ENTITY_PLAYER_HURT:1.0:1.0

# ✅ Correct - damage plays sound automatically
actions:
  - damage: 2.0
  - actionbar: "You're burning in sunlight![100]"
```

### Best Practices

> [!TIP]
> **Test conditions individually** - Use `/races debug mechanic IS_IN_SUNLIGHT` before combining multiple conditions

> [!TIP]
> **Keep triggers efficient** - Use `PER_SECOND` instead of `PER_TICK` when possible (20x less load)

> [!WARNING]
> **Case Sensitivity**
> - Condition names are case-insensitive (`IN_WATER` = `in_water`)
> - Material names MUST be uppercase (`TORCH`, not `torch`)
> - Biome names MUST be uppercase (`DESERT`, not `desert`)
> - Permission nodes are case-sensitive