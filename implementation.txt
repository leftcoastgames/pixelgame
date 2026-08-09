# LUCRETIA: WHIMSICAL MAINTENANCE - GARAGE YURI EXPANSION
## Technical Design Document (CD50 Composable Architecture V2)

**Architecture Version:** V2 (Plans 19–28)
**Engine:** Godot 4.x (CharacterBody2D based)
**Paradigm:** Composition over Inheritance, Signal-Driven, CDBody State Management

---

## 1. Architectural Overview: The CDBody Paradigm

In a 2D platformer defined by radical movement shifts (8+ power-ups, co-op tag-team mechanics, flight vs. ground states), dynamically adding/removing components or manually toggling physics processes creates chaos.

We leverage **Plan 28 (CDBody)** as the core state machine for the player entities. Instead of instantiating power-ups at runtime, all possible states (Default Kit, Pogo, Bomb, Active Player, AI Follower) are pre-wired as dormant `CDBody` containers in the editor. Changing a power or swapping characters is simply emitting a signal to sleep one `CDBody` and wake another.

**Key CDBody Rules for this Implementation:**
1.  **Sleep = Freeze:** Disconnects tracked bus connections, disables collision shapes, stops physics processing. Blackboard and groups are preserved.
2.  **Wake = Resume:** Reconnects tracked bus connections, enables collision shapes, resumes physics processing.
3.  **Tracking Requirement:** All components inside a `CDBody` MUST use `self.bus_connect()` instead of `entity.bus_connect()` to allow the container to track and sever their connections cleanly during sleep.

---

## 2. Core Entity Design: The Pre-Wired Player

Both Lucretia and Clementine are identical `CDEntity` scenes. Their scene trees contain every possible power and control paradigm, organized under `CDBody` nodes. Only one control body and one power body are awake at a time.

### Player Scene Tree

```text
CDEntity (CharacterBody2D)
  ├── Core Components (Always Active - NOT in a CDBody)
  │   ├── GravityLeg (STEERING 20)
  │   ├── HealthpoolGuts (STATE 50)
  │   ├── PartnerLinkGuts (STATE 50) - Tracks co-op state
  │   ├── PlayerSpriteFace (VISUAL 60) - Base outfit, handles Red Modulation
  │   └── PowerManagerGuts (STATE 50) - Routes power signals to CDBodies
  │
  ├── CDBody "ActiveControlsBody" (Initial Awake: True)
  │   ├── sleep_signals: ["swap_to_ai"]
  │   ├── wake_signals: ["swap_to_player"]
  │   ├── PlayerPlatformBrain (INTENT 10)
  │   └── GroundMovementLeg (STEERING 20)
  │
  ├── CDBody "AIFollowBody" (Initial Awake: False)
  │   ├── sleep_signals: ["swap_to_player"]
  │   ├── wake_signals: ["swap_to_ai"]
  │   ├── AIFollowBrain (INTENT 10)
  │   └── FollowMovementLeg (STEERING 20)
  │
  ├── CDBody "DefaultKitBody" (Initial Awake: True)
  │   ├── sleep_signals: ["power_gained"]
  │   ├── wake_signals: ["power_lost"]
  │   ├── LassoArm (INTERACTION 40)
  │   ├── FlightLeg (STEERING 20)
  │   └── LassoOutfitFace (VISUAL 60)
  │
  ├── CDBody "PogoBody" (Initial Awake: False)
  │   ├── sleep_signals: ["power_lost"]
  │   ├── wake_signals: ["power_pogo"]
  │   ├── PogoLeg (STEERING 20)
  │   ├── PogoArm (INTERACTION 40)
  │   └── PogoOutfitFace (VISUAL 60) - Sundress/Petticoat
  │
  ├── CDBody "BombBody" (Initial Awake: False)
  │   ├── sleep_signals: ["power_lost"]
  │   ├── wake_signals: ["power_bomb"]
  │   ├── BombArm (INTERACTION 40)
  │   ├── BombAmmoGuts (STATE 50)
  │   ├── BombJumpLeg (STEERING 20)
  │   └── BombOutfitFace (VISUAL 60) - Cheerleader
  │
  └── ... (Umbrella, Skates, YoYo, Surfer, Magnet, Jackhammer CDBodies)
```

---

## 3. The Power System via CDBody

Acquiring a power is no longer a scene instantiation event. It is a state transition managed by `PowerManagerGuts` and executed by `CDBody`.

### PowerManagerGuts (State 50)

Listens for the absorb intent, reads the enemy type, and broadcasts the specific wake signal for the corresponding power body.

```gdscript
func _on_initialize():
    # Using self.bus_connect for tracking!
    # (Even though Guts is not in a CDBody, it's good practice)
    self.bus_connect("absorb_enemy", _on_absorb_enemy)

func _on_absorb_enemy():
    var enemy_type = entity.blackboard.get("absorbed_type", "")

    # 1. Tell the default kit to go to sleep
    entity.bus_emit("power_gained")

    # 2. Tell the specific power body to wake up
    match enemy_type:
        "pogo_enemy": entity.bus_emit("power_pogo")
        "bomb_enemy": entity.bus_emit("power_bomb")
        "magnet_enemy": entity.bus_emit("power_magnet")
        # etc...

    # 3. Store current power for HUD/CRT display
    entity.blackboard["current_power"] = enemy_type
```

### The Sleep/Wake Transition (Priority 90)

When `"power_gained"` is emitted:
1.  `DefaultKitBody` hears its `sleep_signal`. It queues sleep via `CDUpdater`.
2.  The Lasso's collision shapes are disabled. The Lasso Arm disconnects from the "action" signal. FlightLeg stops processing.

When `"power_pogo"` is emitted:
1.  `PogoBody` hears its `wake_signal`. It queues wake via `CDUpdater`.
2.  PogoLeg reconnects its "move" signal. PogoOutfitFace becomes visible. Pogo collision shapes enable.

Because CDUpdater processes Sleep before Wake on the same frame, the transition is seamless. There is no frame where both are active, and no frame where neither is active.

---

## 4. The Tag-Team System (Garbage Yuri Co-Op)

Swapping between Lucretia and Clementine is an identical `CDBody` pattern, managed at the Game Bus level so both entities sync up on the same frame.

### The Swap Director (Stage Component - Rules 70)

A simple stage component that listens for the "swap_characters" input and broadcasts to both entities.

```gdscript
func _on_initialize():
    game.bus_connect("swap_request", _on_swap)

func _on_swap():
    # The director doesn't know about CDBodies. It just emits a game state change.
    game.bus_emit("swap_active_character")
```

### Player Entity Reaction

Both Lucretia and Clementine have `ActiveControlsBody` and `AIFollowBody`.

*   **Lucretia's `ActiveControlsBody`**: `sleep_signals: ["swap_active_character"]` (if currently active), `wake_signals: ["swap_to_lucretia"]`
*   **Clementine's `AIFollowBody`**: `sleep_signals: ["swap_to_clementine"]`, `wake_signals: ["swap_active_character"]` (if Clementine is becoming active)

To keep wiring simple, `PartnerLinkGuts` on each entity intercepts the global swap signal and routes it correctly to the local entity bus.

```gdscript
# PartnerLinkGuts (on Clementine)
func _on_initialize():
    game.bus_connect("swap_active_character", _evaluate_swap)

func _evaluate_swap():
    if entity.blackboard.get("role") == "ACTIVE":
        entity.bus_emit("swap_to_ai")       # Sleeps ActiveControlsBody
        entity.bus_emit("swap_to_follow")    # Wakes AIFollowBody
        entity.blackboard["role"] = "INACTIVE"
    else:
        entity.bus_emit("swap_to_player")    # Wakes ActiveControlsBody
        entity.bus_emit("swap_to_idle")      # Sleeps AIFollowBody
        entity.blackboard["role"] = "ACTIVE"
```

When Clementine's `AIFollowBrain` wakes, its `self.bus_connect("move_to", ...)` calls are automatically re-established, and it immediately begins calculating follow intent based on Lucretia's position.

---

## 5. Co-Op Combo Detection (Nested CDBody)

When Lucretia and Clementine combine powers (e.g., Magnet + Yo-Yo = Slingshot), we use **Nested CDBodies**.

Inside `MagnetBody`, there is a solo movement leg and a nested `CDBody` for the combo state.

```text
CDBody "MagnetBody"
  ├── wake_signals: ["power_magnet"]
  ├── sleep_signals: ["power_lost"]
  ├── MagnetLeg (STEERING 20)
  ├── MagnetArm (INTERACTION 40)
  └── CDBody "MagnetComboBody" (Initial Awake: False)
      ├── wake_signals: ["combo_magnet_yoyo"]
      ├── sleep_signals: ["combo_lost", "power_lost"]
      └── MagnetSlingshotLeg (STEERING 20)
```

A `ComboDirector` (Stage Component) watches both players' `blackboard["current_power"]`. If it sees the valid combination, it emits `"combo_magnet_yoyo"` on the game bus. The `MagnetComboBody` inside the active player wakes, adding the slingshot velocity modifier on top of the standard magnet movement.

---

## 6. Visual Gags: The Garbage Yuri Pipeline

Visual gags must respect the sleep/wake cycle. An outfit face inside a sleeping `CDBody` will automatically hide/disable because its `_on_sleep()` virtual turns off its processing.

### BlushModulationFace (Visual 60)

This component sits in the Core Components (always active) because Lucretia can blush whether she has the Lasso or the Pogo Stick equipped.

```gdscript
func _on_initialize():
    # Tracked connections!
    self.bus_connect("healing_kiss", _on_blush_trigger)
    self.bus_connect("hand_hold", _on_blush_trigger)
    self.bus_connect("couples_yoga", _on_blush_trigger)

func _on_blush_trigger():
    _blush_timer = 1.5

func _process(delta):
    if _blush_timer > 0:
        _blush_timer -= delta
        entity.modulate = Color.RED # The signature red face modulation
    else:
        entity.modulate = Color.WHITE
```

### KissHealArm (Interaction 40)

This arm is also in the Core Components. It triggers the heal and the visual gag simultaneously.

```gdscript
func _on_initialize():
    self.bus_connect("action", _on_action)

func _on_action():
    var action = entity.blackboard.get("action", "")
    if action != &"heal": return

    var partner = entity.blackboard.get("partner_entity", null)
    if not is_instance_valid(partner): return

    var partner_in_range = entity.blackboard.get("partner_in_range", false)
    if not partner_in_range: return

    # 1. Apply heal
    partner.blackboard["heal_amount"] = 2
    partner.bus_emit("heal")

    # 2. Trigger the visual gag on BOTH entities
    entity.bus_emit("healing_kiss")
    partner.bus_emit("healing_kiss")
```

---

## 7. Level Design Implementation: The CRT Work Order

### WorkOrderCard (Cards - Rules 70)

Managed by a `CDStage` so it can be put to sleep when the level is complete, freezing its timers and disconnecting its UI updates.

```gdscript
func _on_initialize():
    game.bus_connect("level_started", _on_level_start)

func _on_level_start():
    var zone = game.blackboard.get("current_zone", "UNKNOWN")
    var issue = game.blackboard.get("current_issue", "GENERAL MAINTENANCE")
    $CRTLabel.text = "TICKET #%04d\nZONE: %s\nISSUE: %s\nSTATUS: OVERDUE" % [randi() % 9999, zone, issue]
```

### Environment Puzzles (Marks - Rules 70)

Puzzles use `CDMark` to detect entity presence. Because `CDBody` automatically disables collision shapes under its children when sleeping, a player in "AI Follow" mode whose `AIFollowBody` is awake but whose `PogoBody` is asleep **cannot** accidentally trigger a pressure plate that requires the Pogo collision shape. The physics layering is handled implicitly by the sleep cycle.

---

## 8. Anti-Pattern Mitigation in Platformer Context

### The "Dueling Legs" Anti-Pattern (Solved by CDBody)
In older CD50, putting two `velocity_set` Legs on one entity caused dueling overrides. With `CDBody`, `GroundMovementLeg` and `FlightLeg` are in separate bodies (`ActiveControlsBody` and `DefaultKitBody`). Because only one body is awake at a time, they never evaluate on the same frame. The accumulator is safe.

### The "Forgotten Disconnect" Anti-Pattern (Solved by Tracking)
Previously, a power-up component might forget to disconnect from `"move"` in `_on_entity_deactivating()`. By using `self.bus_connect()` inside a `CDBody`, the container guarantees the disconnection when the body sleeps. If `BombArm` is asleep, it literally cannot hear the "action" signal, preventing it from throwing bombs while the Pogo power is active.

### The "Coyote Time" Platformer Trap
Coyote time belongs in `PlayerPlatformBrain` (Intent 10), which is inside `ActiveControlsBody`. When the player swaps to Clementine, Lucretia's `ActiveControlsBody` sleeps. Her coyote timer is perfectly preserved inside the Brain's internal state (since Sleep preserves state, unlike Pool deactivation). If the player swaps back to Lucretia mid-air, she wakes up, her Brain resumes processing, and she still has those remaining coyote frames to make the jump.
