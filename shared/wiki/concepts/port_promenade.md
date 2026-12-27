---
name: "Port Promenade"
summary: "The walkway along the harbour."
known:
  everyone: knows
parent: port_elpis
place_id: port_promenade
backdrop: port-promenade
entry_minutes: 2
map: { plane: "New Eridu", x: 4.9700, y: 4.0048 }
connections:
  - to: port_elpis
    ways:
      - { by: "walk", minutes: 2 }
    note: "The way in."
  - to: torchlit_lighthouse
    ways:
      - { by: "walk", minutes: 3 }
---

# Port Promenade

Rust, gulls, a kiosk, and a long view over the containers. Anglers nod at each other and say nothing.
