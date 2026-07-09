# Caravans & Convoys - Automatic Trade

*Automatic overland trade, hauled by real horse-drawn wagons.*

![A caravan wagon loading cargo from a linked chest](images/cargo-loading.png)

Caravans & Convoys turns long-distance trade into a living, physical thing. Place a Caravan Dock next to a chest, post an offer (say, send 64 iron and want 10 diamonds back), whitelist a trading partner, and a horse-drawn wagon hauls the goods across the map on its own. Nothing teleports: every trade rides a real wagon down a real, road-aware route, so a caravan can be raided, stranded, or wrecked before it ever arrives. Post Hundred Years War soldiers as escorts and they ride along, turning hostile on anyone but the owner who cracks open the cargo.

The mod runs perfectly well on its own and integrates softly with trotting_wagons, Hundred Years War, and MineColonies when those mods are present. The Dock and its trade ledger work on pure NeoForge; a caravan can only physically launch once trotting_wagons is installed to supply the wagon.

> **The Dock never owns your chest.** It reads the inventory beside it through the standard item-handler capability, so hoppers, pipes, and MineColonies couriers keep stocking and draining that chest exactly as they always did. The Dock only pulls the agreed bundle at the very moment a matched trade departs.

## Crafting

The Caravan Dock is the mod's only placed block, and it appears in the Functional Blocks creative tab. It crafts in a standard grid:

```
P P P
P C P
I I I
```

`P` = any Planks (tag `minecraft:planks`), `C` = Chest, `I` = Iron Ingot. Yields one Caravan Dock.

![The Caravan Dock block placed in the world](images/cargo-dock-block.png)

## Controls

The Dock has no keybinds. Everything is driven from its terminal, which only the owner (the player who placed it) can open.

![The Caravan Dock trade terminal](images/cargo-dock-ui.png)

| Action | How |
|---|---|
| Open the trade terminal | Right-click the Caravan Dock (owner only) |
| Set the export or import item | Click a held item onto the Export or Import ghost slot; it copies the item type only and never consumes the stack. An empty-hand click (or shift-click) clears the ghost |
| Adjust amounts | The `-64` / `-1` / `+1` / `+64` stepper buttons on each row |
| Open Settings | The cogwheel side tab: whitelist and self-trade |
| Add a whitelist partner | In Settings, type a name and press `+` or Enter; click `[x]` to remove; press Save |
| Toggle self-trade | The "Trade with your own docks" button in Settings |
| Open the Caravan panel | The currency (£) side tab |
| Launch a caravan | In the Caravan panel, place a trotting_wagons wagon in the wagon slot and press Start Operation |
| Add escorts | Drop Hundred Years War soldier scrolls in the linked chest before you press Start Operation (up to 10 are posted) |
| Turn escorts hostile | A non-owner right-clicking the wagon or its coach makes every posted guard attack them |

## How It Works

### The Dock and its linked chest

A Caravan Dock claims whoever places it as its owner. On placement it scans its six neighbours for the first block that exposes an item-handler (a chest, barrel, MineColonies rack, and so on) and treats that as its linked stock. It never takes ownership of that inventory, so other automation keeps filling and emptying it as normal. The terminal shows this stock as a live grid, and you can shift-click items between it and your own inventory.

### Offers and mirrored matching

Each Dock posts one offer: an Export item and amount it will send, plus an Import item and amount it wants back. Two Docks trade only when their offers mirror exactly; that is, A's export item and amount equal B's import item and amount, and the reverse holds as well. There are no partial or approximate deals: a route ships the full agreed bundle or nothing at all.

Before a Dock will load goods, it must keep a surplus floor in the linked chest (64 of the exported item by default), so a trade only fires from genuine overflow and never drains your working stock to zero.

### Whitelisting and self-trade

Cross-player routes require both owners to whitelist each other by name, a mutual gate that keeps trade consensual on both ends. A single player who owns both ends of a route must instead enable "Trade with your own docks" on both Docks; without that toggle, a Dock will not trade with its owner's other Docks.

### Launching a caravan

Trading is not free: you supply the vehicle. Place a trotting_wagons wagon item in the Caravan panel's wagon slot and press Start Operation. The Dock then spawns that wagon at a clear spot a few blocks out, hitches two tamed draft horses to its shafts, and seats a Wagon Coach driver (one of five random skins) on the bench. If Hundred Years War is installed, any soldier scrolls in the linked chest are posted as escorts (up to 10) and ride with the caravan. The draft horses are invulnerable, so stray damage cannot strand a haul, but the escorts and the coach can be killed.

![Hundred Years War soldiers escorting a convoy](images/convoy-guards.png)

### The haul: real wagons on real routes

When a Dock finds a matched partner, it extracts both halves of the trade from the two chests into escrow, then dispatches the wagons. With rendezvous enabled and both Docks holding an idle wagon, the two convoys drive out to meet on parallel lanes near the midpoint, pull up alongside each other, pause for a visible cargo swap, then each hauls its new load home and deposits it in the partner's chest. If only one Dock has a ready wagon, a single-wagon failsafe sends that lone convoy out to fetch and carry both loads itself. Goods that cannot fit on arrival spill as items at the destination Dock.

Because the load physically travels, it is exposed the whole way: a caravan can be ambushed, its horses killed to open an attack window, its coach slain, or the wagon wrecked outright. Configurable respawn cooldowns govern how quickly a downed horse or coach is replaced, and a wagon that makes no progress for too long flags itself stuck and trips the single-wagon failsafe.

### Losing a wagon, and the Dock grace period

If a caravan is destroyed, the Dock stands down and asks you to re-supply a wagon and press Start Operation again. If the Dock block itself is broken while a caravan is out, a grace timer of about 30 seconds starts: rebuild a Dock in time and it re-homes the orphaned caravan, inheriting the old Dock's offer, whitelist, and settings. Let the timer run out and the caravan goes derelict, its cargo left free for anyone to loot. Breaking a Dock that still holds an un-launched wagon returns that wagon to you as an item.

## Configuration

All values live in `config/caravansconvoys-common.toml`. Several keys govern the wagon, pathfinding, and escort systems that a caravan uses in transit.

### `trade`

| Key | Default | What it does |
|---|---|---|
| `wagonCargoStacks` | 6 | Max stacks a single run can carry, regardless of wagon slots (1 to 27) |
| `defaultSurplusFloor` | 64 | Items of each type always left in the exported chest before loading (0 to 100000) |
| `allowPartialShipments` | false | Off by design: a route always ships the full agreed bundle or nothing |
| `requireMutualWhitelist` | true | Cross-player routes need both owners to whitelist each other |
| `maxLinksPerDock` | 4 | Cap on simultaneous trade links from one Dock (1 to 64) |

### `wagon`

| Key | Default | What it does |
|---|---|---|
| `rendezvousEnabled` | true | Main mode: two wagons meet and swap. If false, always use the single-wagon failsafe |
| `meetSwapSeconds` | 5 | Seconds the wagons stand still to visibly swap cargo when they meet (0 to 120) |
| `stuckAfterSeconds` | 20 | No-progress time before a wagon flags itself stuck and trips the failsafe (3 to 600) |
| `horseRespawnSeconds` | 45 | Cooldown before a dead draft horse respawns, the ambush window (0 to 600) |
| `coachRespawnSeconds` | 30 | Cooldown before a killed Coach is replaced at the wagon (0 to 600) |
| `wagonRepairItem` | `minecraft:iron_ingot` | Item charged to rebuild a wrecked wagon |
| `wagonRepairAmount` | 16 | How many of that item a repair costs (0 = free redeploy, 0 to 6400) |
| `cargoDropsOnWreck` | true | A destroyed wagon spills its cargo as items at the wreck |

### `pathfinding`

| Key | Default | What it does |
|---|---|---|
| `roadSurfaceMult` | 0.40 | Path-cost multiplier on a road; lower means more strongly preferred (0.05 to 1.0) |
| `elevationPenalty` | 6.0 | Path cost added per block of climb; higher hates hills more (0.0 to 100.0) |
| `maxStepHeight` | 1 | Tallest step a wagon may climb without a ramp or road (1 to 4) |
| `roadMinRun` | 3 | Contiguous uniform blocks needed to count as a road (1 to 16) |

### `guards`

| Key | Default | What it does |
|---|---|---|
| `escortsEnabled` | true | Allow posting HYW soldiers as escorts (ignored if HYW is absent) |
| `guardSlots` | 4 | Max scrolls or escorts a single wagon (or dock) can carry (1 to 9) |
| `guardHostileOnTheft` | true | A non-owner opening the wagon turns posted guards hostile to them |
| `guardRepostSeconds` | 90 | Cooldown to repost a fallen guard from remaining scrolls (0 to 600) |

## Compatibility

All three integrations are reflective, so there are no external Maven coordinates and the mod compiles and boots against pure NeoForge.

- **trotting_wagons** (optional): supplies the physical wagon entity, the two hitched horses, and the driver's whip. You must place one of its wagon items in the Dock to launch a caravan; without the mod the Dock and ledger still work, but a caravan cannot physically deploy.
- **Hundred Years War** (optional): its soldier scrolls, dropped in the linked chest, become caravan escorts. Each escort is set up with the owner and gear tier baked into its scroll, does not need feeding, will not despawn, and never friendly-fires other members of the same caravan.
- **MineColonies** (optional): because the Dock reads its stock through the standard item-handler capability and never owns it, MineColonies racks and couriers can stock and drain the linked chest normally.

## Commands

This mod ships no player-facing commands.

## Supported Versions

- **Minecraft:** 1.21.1
- **Loader:** NeoForge
- **Mod ID:** `caravansconvoys`
- **Version:** 1.0.0

## Available on CurseForge

Find this and more of Barunn's work here: [https://www.curseforge.com/members/barunn/projects](https://www.curseforge.com/members/barunn/projects)
