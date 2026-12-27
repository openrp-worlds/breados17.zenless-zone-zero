---
name: "Random Play Shop Floor"
aliases:
  - "the shop floor"
  - "the counter"
summary: "Shelves, the counter, and a sofa for people who can't decide."
known:
  everyone: knows
parent: random_play
place_id: rp_shop_floor
backdrop: random-play-shelves
entry_minutes: 1
map: { plane: "New Eridu", x: 8.1620, y: 2.9427 }
connections:
  - to: random_play
    ways:
      - { by: "walk", minutes: 1 }
    note: "The way in."
  - to: rp_workroom
    ways:
      - { by: "walk", minutes: 1 }
---

# Random Play Shop Floor

The tapes on the front table change every day, and somebody has thought about them. [[bangboo|Bangboo]] [[bangboo-18|Number 18]] does the restocking.
