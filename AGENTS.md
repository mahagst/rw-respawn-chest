# rw-respawn-chest - loot chest refill
Rising World server plugin (Unity API **0.9.4.5**): admin looks at a chest, saves  
contents as template. After loot, `next_refill` is set; a global 1 s tick (only  
while pending) RESETs due chests.

See root [`AGENTS.md`](../AGENTS.md) for chat language, Javadoc, and disable rules.

## Flow
```text
1. Admin fills chest, looks at it, /make-refill 60
2. Store storage/object id + chunk/pos/type + creation_date + snapshot + interval
3. Player takes loot (inventory or ground drop)
4. RAM hit: if idle, next_refill = getIngameTimestamp() + interval (no restart if pending)
5. 1s tick while pending > 0 (250 ms RESET budget per tick):
     getStorage null or identity mismatch -> drop
     else RESET from RAM template -> next_refill = null
     restore fail: retry; drop after 3 failures
```

States: **idle** (`next_refill == null`) | **pending**. Players install nothing.

## Layout
| File                                       | Role                                         |
| ------------------------------------------ | -------------------------------------------- |
| `RespawnChestPlugin`                       | Lifecycle, admin, commands, LoS, loot stubs  |
| `RefillService`                            | RAM, tick, register/update/now/remove, RESET |
| `RefillRepository`                         | SQLite only                                  |
| `RefillChest`, `TemplateItem`, `Snapshot`  | Row + capture/restore                        |
| `LegacyRespawnDbMigration`, `SqliteSchema` | File migrate / ensureColumn                  |

## Commands
Admins only (`player.isAdmin()`). Else ignore silently (do not cancel).  
Auto-RESET is silent.

| Command                  | Effect                                             |
| ------------------------ | -------------------------------------------------- |
| `/make-refill <minutes>` | Register; template = contents. Else: interval only |
| `/refill-update`         | New template from current contents (pending stays) |
| `/refill-now`            | Immediate RESET; clear pending                     |
| `/refill-remove`         | Drop DB + RAM                                      |
| `/refill-info`           | Interval, pending, remaining, template summary     |
| `/refill-list`           | Active chests, nearest last                        |

Focus: `getObjectElementInLineOfSight(5f, ...)`. LoS only.

Reject: empty chest on new register / update; transient / null storage;  
`/make-refill` without minutes.

Interval: `0` or less -> **5 s**. Else `minutes * 60`, cap **86400**.  
Stored as `interval_seconds`.

**RESET only** (no REFILL mode). Foreign items gone via `clear()`.

**Not in v1:** loot chances, YAML tables, admin UI, always-on periodic respawn,  
put-in as trigger.

## API path
```text
getObjectElementInLineOfSight()
  -> object.getGlobalID()
  -> World.getStorage(globalID)   // chests: storage id == object id
  -> reject transient / null
  -> storage.getItems()
```

- Subtypes: `Item`, `ObjectItem`, `ConstructionItem`, `ClothingItem`  
  (matching `Storage.add*ToSlot`).
- `BlueprintItem`: no add API -- skip slot, log.
- After add: set `durability`, `status`, `value`, `modifier` on returned item.
- RESET: `clear()` + RAM template slot-exact. Empty template does not clear.
- Do not use `ObjectElement.setAttribute` for persistence.
- Triggers: `PlayerStorageToInventoryEvent`, `PlayerDropItemFromStorageEvent`.  
  Putting items in does not start a timer.

## Runtime
```text
onEnable
  -> schema + loadMaps (findAll + findItems -> RAM)
  -> drop/skip empty templates; skip chest this session if item query fails
  -> listeners; wait World.isInitialized() + 5s
  -> getStorage(id) null -> drop
  -> migrate legacy unix next_refill -> world time
  -> seed pendingById; start tick if pending > 0

Loot / command / tick
  -> read event/LoS, then plugin.enqueue (one thread mutates maps)
  -> Loot: RAM miss -> return; already pending -> return
  -> set next_refill; persist DB (log on fail; countdown still runs)

Tick (1s while pending; 250 ms RESET budget)
  -> due when next_refill <= getIngameTimestamp()
  -> null/identity fail -> drop; else RESET from RAM
  -> restore fail: retry; after 3 failures drop + log
```

RAM:
- `chests` -- membership + interval + due
- `templates` -- slot-exact snapshot (RESET / info never read items from SQLite)
- `pendingById` -- storageId -> due world-ms (idle absent)

One repeating Timer (1 s, -1) while pending > 0. No per-chest timers. Due is  
world time; session timer is wake-up only. Pause / empty idle do not advance  
`next_refill`. `created_at` stays unix wall clock.

## Persistence: SQLite
One file per world: `getPath() + "/" + World.getName() + ".db"`.  
`foreign_keys=ON`, prefer `journal_mode=DELETE`, WAL checkpoint on disable.  
Legacy `refill.db` one-shot migrate. Do not rename tables/columns.

```text
refill_chests:
  storage_id PK, object_id,
  chunk_x/y/z, world_x/y/z, object_type,  -- list/register metadata
  creation_date,                          -- Storage.getCreationDate()
  interval_seconds,
  next_refill,                            -- world ms, NULL = idle
  created_at,                             -- unix wall-clock ms
  active                                  -- list filter; refill still runs when 0

refill_items:
  storage_id + slot PK,
  item_kind, type_id, variant, stack,
  durability, status, value, color, info_id,
  modifier                                -- NULL/blank -> Normal
  FK storage_id ON DELETE CASCADE
```

Templates without `modifier` stay valid (`Normal`). Legendary etc. need  
`/refill-update` once so the real modifier is stored.

### Schema evolution
No migration runner. `CREATE TABLE IF NOT EXISTS` + permanent  
`SqliteSchema.ensureColumn` for columns added later. Template:  
[`_tools/templates/SqliteSchema.java`](../_tools/templates/SqliteSchema.java).

### Identity
On due RESET and focused commands with live storage:
1. `getStorage(storage_id)` missing -> **drop**
2. Transient or `creation_date` mismatch -> **drop**

Chunk/object fields are list/register metadata only -- not runtime identity.

## Build
Java **25**. JAR `RespawnChest` -> `plugins/RespawnChest/`.  
`plugin.yml` at `resources/plugin.yml` in the JAR.  
`plugin-api:0.9.4.5` provided; bootstrap once into `.m2`.

```powershell
.\_tools\bootstrap-libs.ps1 -P rw-respawn-chest
cd rw-respawn-chest; mvn -B package
```

## Agent notes
- Package: `de.mahagst.risingworld.respawnchest`
- Loot hot path: RAM `chests` then idle check; SQLite only when arming pending
- Templates in RAM after enable / update; RESET does not query `refill_items`
- Loot, commands, tick mutate maps only via `plugin.enqueue`
- `notes.md` = scratch; this file is the spec
