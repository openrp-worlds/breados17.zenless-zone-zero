---
name: "Resort Reception"
summary: "The front desk. Therese knows every guest by name."
known:
  everyone: knows
parent: fantasy_resort
place_id: resort_reception
backdrop: resort-lobby
entry_minutes: 1
map: { plane: "New Eridu", x: 4.9000, y: 5.2448 }
connections:
  - to: fantasy_resort
    ways:
      - { by: "walk", minutes: 1 }
    note: "The way in."
  - to: aqua_mirage
    ways:
      - { by: "walk", minutes: 1 }
  - to: blazing_waves
    ways:
      - { by: "walk", minutes: 1 }
---

# Resort Reception

Keys on hooks, a fan on the ceiling, and a list of repairs that is finally getting shorter.
