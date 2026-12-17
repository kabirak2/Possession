# Possession (GameProject1)

A single-player, third-person action game built in **Unreal Engine 5.8** (Blueprints + Enhanced Input) featuring three switchable heroes fighting through **Blackbell Wood** and an integrated **Dragon Swamp** boss arena.

---

## Core Mechanics

### Three Playable Heroes
- **Runner (`BP_PlayerA`):** Kusarigama (sickle on a chain) — 5 speed levels (`250–1400 cm/s`), dash, charged leap, air slam, chain grapple (`45 m`), lock-on, boss hogtie, and chain combos (`10` base melee damage).
- **Assassin (`BP_PlayerB`):** Twin scythes — multi-hit combos (`10` scythe damage), dodge (`4.2 m`), scythe throw & recall (`19 m`), fist combos, smoke bomb, and enemy lunge (`3.4 m`).
- **Soldier (`BP_PlayerC`):** Ranged support — scoped sniper (`240` dmg), 9-pellet shotgun (`13` dmg/pellet + `10%` poison shell chance), Desert Eagle (`55` dmg), frag grenades (`4 s` cooldown), and reload.

### Squad & Combat Systems
- **Soul Jump (`E`):** Instantly possess another hero with a ~`0.45 s` camera blend (`BP_ArkhamCamMgr`); the previous hero transitions to AI control (`BP_TeamAIController`).
- **Gather Squad (`H`):** Teleports the other two heroes to formation offsets around the currently controlled hero (`IA_Gather` → `BP_GamePC:GatherSquad`).
- **Health & Knockdown (`BPC_Health`):** Heroes regenerate HP after `6 s` without taking damage; at `0 HP` they go down (`IsDown`) for `3.2 s` before recovering.
- **Limb Damage (`BPC_Limbs`):** Location-based limb damage on the Two-headed Boss and target dummies.

---

## Dragon Swamp Integration (`Blackbell_Wood`)

The **Dragon Swamp** arena (`SM_SwampTerrain_Deep`, `M_SwampWater_Interactive`, swamp foliage/props, and `BP_redDragon_Boss`) is merged into the east-side clearing of `/Game/Blackbell/Blackbell_Wood`:
- **Red Dragon Boss (`BP_redDragon`):**
  - Tagged `Foe` so all three heroes' melee combos, lock-on, AI teammates, and gunfire target and damage it (`1000 HP`).
  - **Phase 1 (`> 60% HP`):** Grounded combat using claw/tail swipes and biting.
  - **Phase 2 (`≤ 60% HP`):** Unlocks flight and fire breath attacks.
  - **Head & Claw Hitboxes:** `CheckClawAndHeadHit` (`MouthSocket` zone) deals `35` HP damage per hit through `BPC_Health.Hurt`.
  - **Ground Fire Burn:** Standing on ground fire patches (`ActiveFireLocations`) deals `10%` hero HP (`10` dmg) every second (`TickFireBurn`).
- **Boss Health Bar UI:**
  - `WBP_DragonHealthBar` displays `"RED DRAGON"` and tracks `Health / 1000` while the Dragon is awake and alive.
  - `WBP_BossHealth` automatically hides when the Red Dragon is active and only appears when `BP_Boss` is within `3500` units.

---

## Keyboard & Mouse Controls (`IMC_Default`)

| Action | Key / Mouse |
| :--- | :--- |
| Move | `W`, `A`, `S`, `D` |
| Look / Camera | Mouse movement |
| Jump / Charged Leap | `Spacebar` |
| Run / Sprint | `Left Shift` |
| Dash / Dodge | `Left Alt` |
| Crouch | `C` or `Left Ctrl` |
| **Switch Hero (Soul Jump)** | **`E`** |
| **Gather All 3 Heroes** | **`H`** |
| Attack / Primary | `Left Mouse Button` |
| Aim / Scope | `Right Mouse Button` |
| Lock On | `Middle Mouse Button` |
| Runner Speed Up / Down | `Mouse Wheel Up` / `Down` |
| Runner Hogtie | `Q` |
| Assassin Smoke Bomb | `F` |
| Soldier Weapons (Sniper / Shotgun / Deagle) | `1` / `2` / `3` |
| Soldier Reload / Frag Grenade | `R` / `G` |
| Pause & Key Rebinding Menu | `P` |
| Toggle Debug | `F10` |

---

## Engine, Linux & MCP Setup
- **Vulkan SM5 + Laptop Optimization:** `Config/DefaultEngine.ini` enables `+TargetedRHIs=SF_VULKAN_SM5` alongside `SF_VULKAN_SM6`, disables hardware ray tracing and Virtual Shadow Maps, caps texture streaming (`1500 MB`), and pairs with `Config/DefaultScalability.ini` for 4 GB VRAM GPUs.
- **Unreal MCP:** `ModelContextProtocol` and `AllToolsets` are enabled in `GameProject1.uproject`, configured in `Config/DefaultEditorPerProjectUserSettings.ini` to auto-start on `http://127.0.0.1:8001/mcp`.
