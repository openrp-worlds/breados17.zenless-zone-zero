---
name: "Vyrium Airship Station"
aliases:
  - "the Airship Station"
summary: "Airships to Booastrum, and the occasional one to the city below the clouds."
known:
  roscaelifer_people: knows
  phaethon: knows
  cunning_hares: knows
parent: vyrium
place_id: airship_station
backdrop: train-station
entry_minutes: 4
map: { plane: "Roscaelifer", x: -0.9600, y: 0.7456 }
connections:
  - to: port_outpost
    ways:
      - { by: "airship", minutes: 25 }
    note: "Up through the clouds. Hold on to your hat."
  - to: transfer_station
    ways:
      - { by: "boat", minutes: 30 }
    note: "Only with somebody who knows the rocks."
  - to: blazelight_hall
    ways:
      - { by: "walk", minutes: 1 }
---

# Vyrium Airship Station

A platform on stilts, a schedule, gulls.
