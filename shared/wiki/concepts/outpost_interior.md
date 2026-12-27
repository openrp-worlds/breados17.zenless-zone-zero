---
name: "Outpost Interior"
summary: "The command building, with the White Star Institute's desks at the back."
known:
  everyone: heard of
  defense_force: knows
  hia: knows
  hand: knows
  phaethon: knows
parent: scott_outpost
place_id: outpost_interior
backdrop: command-centre-screens
entry_minutes: 2
map: { plane: "New Eridu", x: 6.8316, y: 2.1112 }
connections:
  - to: scott_outpost
    ways:
      - { by: "walk", minutes: 2 }
    note: "The way in."
  - to: logistics_shop
    ways:
      - { by: "walk", minutes: 1 }
  - to: hollow_zero_gate
    ways:
      - { by: "walk", minutes: 1 }
---

# Outpost Interior

[[ray|Ray Yersin]] runs the research here and has slept at her desk more often than in her bed. The screens show how strong the swarms are today.
