---
name: "Lumina Galleria"
summary: "The shopping mall."
known:
  everyone: knows
parent: lumina_square
place_id: lumina_galleria
backdrop: lumina-galleria
entry_minutes: 1
map: { plane: "New Eridu", x: 7.0540, y: 3.0616 }
connections:
  - to: lumina_square
    ways:
      - { by: "walk", minutes: 1 }
    note: "The way in."
  - to: hia_club
    ways:
      - { by: "walk", minutes: 1 }
  - to: public_security_office
    ways:
      - { by: "walk", minutes: 1 }
---

# Lumina Galleria

Six floors of things you didn't need this morning. The food court is loud and the toilets are the cleanest in Janus.
