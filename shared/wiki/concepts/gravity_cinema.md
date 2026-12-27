---
name: "Gravity Cinema"
summary: "The cinema on the square."
known:
  everyone: knows
parent: lumina_square
place_id: gravity_cinema
backdrop: gravity-cinema
entry_minutes: 1
map: { plane: "New Eridu", x: 7.0020, y: 3.2044 }
connections:
  - to: lumina_square
    ways:
      - { by: "walk", minutes: 1 }
    note: "The way in."
  - to: capsule_hotel
    ways:
      - { by: "walk", minutes: 1 }
  - to: san_z_studio
    ways:
      - { by: "walk", minutes: 1 }
---

# Gravity Cinema

Big screen, late shows, and a poster wall that the owners of a certain video shop study with professional interest.
