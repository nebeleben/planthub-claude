---
description: Show my plants: current values from every saved PlantHub at a glance
---

Show my plants: call `hubs_list`, then `plants_list` (both read-only), and summarise as one table
with the columns **plant**, **moisture**, **temperature**, **light**, **conductivity**, **battery**,
**last reading**. With more than one hub, add a **hub** column.

- Show missing values as "–". Mark a plant whose reading is `stale` and say how old it is.
- Below the table, one line for anything that needs attention: a hub that doesn't answer, a stale
  plant, a battery under 15 %.
- If no hub is saved, run `hubs_discover` and ask which of the found hubs to save. Don't save one
  without asking.

Don't give watering advice unless asked. Don't change anything.
