---
name: "CCD Square"
summary: "The main square of Booastrum, with the council building and a statue called Interboo."
known:
  roscaelifer_people: knows
  phaethon: knows
  cunning_hares: knows
  city_administration: knows
  high_ambitions: knows
parent: booastrum
place_id: ccd_square
backdrop: ccd-square
entry_minutes: 3
map: { plane: "Roscaelifer", x: 0.0000, y: -0.2000 }
connections:
  - to: booastrum
    ways:
      - { by: "walk", minutes: 3 }
    note: "The way in."
  - to: airspace_control_tower
    ways:
      - { by: "walk", minutes: 2 }
  - to: aurelia_academy
    ways:
      - { by: "walk", minutes: 5 }
  - to: beckford_street
    ways:
      - { by: "walk", minutes: 2 }
  - to: radiowave_corridor
    ways:
      - { by: "walk", minutes: 2 }
---

# CCD Square

People and [[bangboo|Bangboo]] cross it all day. The Small Council meets behind the columns and can be heard outside when it's about money.
