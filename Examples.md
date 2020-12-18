### How to lock a world named "world"
You would by setting the `lock` option to `true`.

Look below for an example:

```
dimensions:
  world:
    lock: true
    permission: "ld.world"
    succeed-message: "Welcome welcome!"
    broadcast-message: "%player_name% has traveled to the world."
    denied-message: "You do not have permission to go to the world."
    locked-message: "world has been locked."
    succeed-sound: CLICK
    denied-sound: CLICK
    locked-sound: CLICK
```
---
