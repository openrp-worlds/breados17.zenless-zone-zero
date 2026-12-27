---
name: "Upper Sanctum"
summary: "The hidden room at the very top of the Control Tower."
known:
  sunbringers: knows
  phaethon: knows
  carinus: knows
  remielle: knows
parent: airspace_control_tower
place_id: upper_sanctum
backdrop: upper-sanctum
entry_minutes: 6
map: { plane: "Roscaelifer", x: 0.0640, y: -0.4400 }
connections:
  - to: airspace_control_tower
    ways:
      - { by: "walk", minutes: 6 }
    note: "The way in."
---

# Upper Sanctum

The first Sunbringer turned herself into a cage here, to hold the Hive Lord Hollow and keep the data coming.
