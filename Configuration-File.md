# Configuration for the Potatoptimize
## You can override the default config via the `potatoptimize.properties` file found in the config folder
```properties Example potatoptimize.properties
mixin.entity = false
mixin.memory.memory_reserve = true
```
## A list of configurations:
* `mixin.entity` - A collection of tweaks relating to entities
  * `mixin.entity.collisions` (true) - Optimizes large entity collisions in portals by removing very tedious checks (pre 1.20 behavior)
  * `mixin.entity.spawning` (true) - Removes useless distance checks and removes checking for nether fortresses if not in the nether
  * `mixin.entity.ticking` (true) - Removes ticking stingers and arrows in mobs that cannot have these projectiles in them

* `mixin.memory` - A collection of tweaks relating to ram usage
  * `mixin.memory.memory_reserve` (false) - Removes the MemoryReserve. This sacrifices stability for lower ram usage
     > **WARNING:** Enabling this optimization may lead to crashes if not enough ram is dedicated on startup with -Xms

* `mixin.random` - A collection of tweaks relating to random number generation
  * `mixin.random.entity` (true) - Replaces all references of Random in Entity with my implementation
  * `mixin.random.generators` (false) - Replaces many RNGs with my implementation of ThreadLocalRandom
  * `mixin.random.math` (true) - Replaces all references of Random in MathHelper with my implementation
  * `mixin.random.unsafe` (false) - Enables Unsafe seed setting on ThreadLocalRandom to enable vanilla parity
    > **WARNING:** Enabling this can potentially cause serious issues, crashes, and/or severely hurt performance
  * `mixin.random.world` (true) - Replaces all references of Random in World with my implementation

* `mixin.threading` - A collection of tweaks relating to async or multithreaded methods
  * `mixin.threading.client_tick` (true) - Moves lots of logic off the Render Thread to reduce load
  * `mixin.threading.paletted_container` (true) - Removes a lot of locks in PalettedContainer, replacing them with "synchronized"
