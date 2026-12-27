---
name: "Industrial Port"
aliases:
  - "the Industrial Port"
summary: "The harbour and factory side of Zenith Aerospace City. Part of it still works."
known:
  everyone: heard of
  hia: knows
  porcelumex_people: knows
  yunkui_summit: knows
  spook_shack: knows
  krampus: knows
  phaethon: knows
parent: lemnian_hollow
place_id: aerospace_port
backdrop: aerospace-port
entry_minutes: 12
map: { plane: "New Eridu", x: 2.8972, y: 4.0820 }
connections:
  - to: satellite_town
    ways:
      - { by: "walk", minutes: 25 }
    note: "The workers' road, with a sign at every kilometre."
  - to: lumite_side
    ways:
      - { by: "walk", minutes: 20 }
      - { by: "mine train", minutes: 6 }
    note: "Follow the rails."
  - to: lemnian_hollow
    ways:
      - { by: "walk", minutes: 12 }
    note: "The way in."
---

# Industrial Port

[[porcelumex_people|Porcelumex]] keeps enough machines running here to pay for the rest.
