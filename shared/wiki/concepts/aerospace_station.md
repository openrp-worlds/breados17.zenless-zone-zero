---
name: "Aerospace Station"
summary: "The launch hall of the space centre."
known:
  everyone: heard of
  hia: knows
  yunkui_summit: knows
  phaethon: knows
parent: research_center
place_id: aerospace_station
backdrop: missile-silo
entry_minutes: 5
map: { plane: "New Eridu", x: 2.7016, y: 4.3524 }
connections:
  - to: research_center
    ways:
      - { by: "walk", minutes: 5 }
    note: "The way in."
  - to: clocktower_plaza
    ways:
      - { by: "walk", minutes: 3 }
---

# Aerospace Station

One rocket never flew. It's still on the rails.
