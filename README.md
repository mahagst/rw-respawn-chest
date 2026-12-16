# RespawnChest - loot chest refill
Server-side Rising World plugin: register a placed chest as a quiet loot  
respawn point. After players loot it, a pending due time starts and contents  
reset to your saved template. Players install nothing.

| Item    | Value                               |
| ------- | ----------------------------------- |
| API     | Rising World Plugin API **0.9.4.5** |
| License | MIT -- [LICENSE](LICENSE)           |

## How it works
1. Place a chest and put the desired loot inside.
2. Look at the chest.
3. Run `/make-refill <minutes>`.
4. When someone takes items out (inventory or ground drop), a pending due time  
   is stored (**world time**: pause / empty idle do not count). Further loot  
   does not restart it.
5. When due: chest cleared, template restored (RESET). A 1 s tick runs only  
   while at least one chest is pending (up to 100 resets per tick).

Notes:
- Putting items **into** the chest does not start a refill.
- Respawn is silent (no broadcast).
- Only the admin who runs a command gets chat feedback.

## Commands
Admin only. Look at the chest first; chat **with** leading `/`.

| Command                  | Effect                                                           |
| ------------------------ | ---------------------------------------------------------------- |
| `/make-refill <minutes>` | Register; contents = template. Already registered: interval only |
| `/refill-update`         | Save current contents as template (pending stays)                |
| `/refill-now`            | Reset now; clear pending                                         |
| `/refill-remove`         | Unregister                                                       |
| `/refill-info`           | Interval, pending, remaining, template size                      |
| `/refill-list`           | Registered chests nearest-first                                  |

Interval:
- Delay after loot until reset, in **world time**.
- `0` (or less) -> **5 seconds** (testing).
- Maximum: **24 hours** (`1440` minutes).

Rules:
- Empty chests cannot be registered or template-updated.
- `/make-refill` on a registered chest only changes the interval (same = no-op).
- RESET empties completely, then restores the template slot-exact. Extra player  
  items that were not in the template are gone.

## Install
```text
Plugins/RespawnChest/RespawnChest.jar
Plugins/RespawnChest/<WorldName>.db
```

Legacy `refill.db` moves to the world db on first start if the world file is  
missing. After world ready + 5 s, registrations whose storage is gone are  
dropped. Pending due uses `Server.getIngameTimestamp` (not wall-clock). Legacy  
unix `next_refill` converts once on load. Remaining delay survives restart.

Agent/spec details: [AGENTS.md](AGENTS.md).
