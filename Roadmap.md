please convert to issues to discuss

- move to box2d.
- tanks follow breadcrumbs.
- upgrades should be in levels
- separate chasis, turret, armor and battery.
- can stack onto current hand by touching same part.
- throwing items a small distance
- player can invest into upgrading tank factories
- upgrade stashs from risk of rain



# move to box2d.

- reason
  - more reliable engine
  - allows detach physics from physics (headless)
  - runs on setInterval(), while phaser runs on requestAnimationFrame()
  - future server can then run at 30fps while the client runs at 60
- requirements
  - physics system class
  - constructed at base level,
  - is passed to phaser instead of created by phaser scenes
  - exposes whatever needed for now. we need to make box2d happen first

# tanks follow breadcrumbs.

- tanks should auto-collect the nearest item
- added value: players can control tanks indirectly by adding or removing items on the ground
- tanks auto apply upgrade if in contact
- remove, or massively 8ncrease, item despawn time

# upgrades should be in levels

- so that tank upgrades will be more obvious
- upgrades can be in xp form,
- accumulate attack speed xp to upgrade attack speed
- or accumulate turret xp to upgrade turret range, dmg, attack speed

# separate chasis, turret, armor and battery.

- items dropped by tank should be easy to sopt out
- separate items into these departments
- drop them, scatter them, make a mess
- remove tool tip text
- use graphic to note upgrade level

# can stack onto current hand by touching same part.

old behaviour:

- press c to pick up
- drop onto another box to swap
- 

# throwing items a small distance

  - press c to pick up.
  - press c and release c without arrow to drop right here
  - press-hold c
    - and then add direction key
      - player will stand still, but aim at the arrow direction (prepare for future joystick control)
    - if release c before direction
      - throw at aimed direction and resume moving in said direction
    - if release direction and then release c
      - drop in place

# Upgrade stashes

- Borrowed from Risk of Rain
- throw in whatever item and trade total xp to draw a random item
- shrines that trades specified item with specified item of lower xp
- crafting bench that combines items into a unique item