---
name: "Cobble Goods"
summary: "The corner shop."
known:
  roscaelifer_people: knows
  phaethon: knows
  cunning_hares: knows
parent: beckford_street
place_id: cobble_goods
backdrop: supermarket-aisles
entry_minutes: 1
map: { plane: "Roscaelifer", x: -0.4780, y: 0.2388 }
connections:
  - to: beckford_street
    ways:
      - { by: "walk", minutes: 1 }
    note: "The way in."
  - to: greysky
    ways:
      - { by: "walk", minutes: 1 }
---

# Cobble Goods

Nails, soap, sweets, string.
