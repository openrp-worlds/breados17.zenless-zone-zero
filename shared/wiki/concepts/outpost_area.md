---
name: "Outpost Yard"
summary: "The open part of the camp: trucks, tents, and a landing pad."
known:
  everyone: heard of
  defense_force: knows
  hia: knows
  hand: knows
  phaethon: knows
parent: scott_outpost
place_id: outpost_area
backdrop: desert-pylon-camp
entry_minutes: 1
map: { plane: "New Eridu", x: 6.7296, y: 1.9276 }
connections:
  - to: scott_outpost
    ways:
      - { by: "walk", minutes: 1 }
    note: "The way in."
---

# Outpost Yard

Soldiers eat standing up here. The dome of [[hollow_zero|Hollow Zero]] takes up half of the sky.
