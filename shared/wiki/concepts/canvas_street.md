---
name: "Canvas Street"
summary: "Old workers' housing next to a Hollow. The Red Fang Gang started here."
known:
  everyone: knows
parent: janus_quarter
place_id: canvas_street
backdrop: building-back-street
entry_minutes: 20
map: { plane: "New Eridu", x: 7.4200, y: 1.8700 }
connections:
  - to: vulcan_quarter
    ways:
      - { by: "metro", minutes: 20 }
      - { by: "car", minutes: 25 }
    note: "The workers' line."
  - to: scott_outpost
    ways:
      - { by: "car", minutes: 12 }
      - { by: "bus", minutes: 20 }
    note: "A military checkpoint in the middle."
  - to: cretan_hollow
    ways:
      - { by: "metro", minutes: 10 }
      - { by: "walk", minutes: 45 }
    note: "The metro turns back one stop before the Hollow."
---

# Canvas Street

Cheap walls, good graffiti. The Red Fang Gang was a neighbourhood gang that looked after its own until its leader sold the street out. Then [[dead_end_hollow|Dead End Hollow]] swallowed the back half of it.
