Villagers plan their actions using three slots for a state machine. The state machine has about 255 states though some might be invalid or work in combination.

Each villager has an action
```c
enum class VILLAGER_STATES : uint8_t { /* ... */ };
struct Action {
  VILLAGER_STATES current_state;
  VILLAGER_STATES final_state;
  VILLAGER_STATES previous_state;
  uint16_t turns_since_state_change;
};
```

The states can be viewed in `Scripts/InfoScript*.txt` under the names `HELP_TEXT_STATE_*`.

Each state has function table associated with them in a state table.
```c
struct StateTableSubEntry {
  uint32_t (__thiscall *function)(Living* this); ///< Optional, full signature unknown
  uint32_t field_0x4; ///< always 0
  uint32_t field_0x8; ///< always 0, missing on mac version
  uint32_t field_0xc; ///< -1 when function is NULL else 0
};
struct StateTableEntry {
  struct StateTableSubEntry state;       ///< run every turn
  struct StateTableSubEntry entry_state; ///< run when transitioning into this state
  struct StateTableSubEntry exit_state;  ///< run when transitioning out of this state
  struct StateTableSubEntry save_state;  ///< used while saving game
  struct StateTableSubEntry load_state;  ///< used while loading game
  struct StateTableSubEntry field_0x50;  ///< function unknown, possibly related to animation
  struct StateTableSubEntry field_0x60;  ///< function unknown, possibly related to animation
  struct StateTableSubEntry field_0x70;  ///< function unknown, possibly related to animation
  struct StateTableSubEntry field_0x80;  ///< function unknown, possibly related to animation
};
struct StateTable {
  struct StateTableEntry entries[VILLAGER_STATES_COUNT];
};
```

When a state is changed externally, such as when a villager is picked up, the `current_state` is backed up into `previous_state`. This allows the villager to resume their activity after the interruption is over.

Combination states are possible by having `current_state` be some transitional state and the target action being set in `final_state`. Examples of this are walking to a build site will have the `STATE_MOVE_TO_POS` state in the `current_state` and the `STATE_ARRIVES_AT_BUILDING_SITE` as the `final_state` or when a villager is farming, they will have the `current_state` as `STATE_WAIT_FOR_ANIMATION` while planting seeds and the `final_state` as `STATE_FARMER_PLANTS_CROP` so that he may walk to another position and restart the animation.