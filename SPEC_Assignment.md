# Assignment Spec: First-Person Shooter (Simplified)

This document translates the assignment requirements and describes how to simplify the current project to match them. Implement in Unreal Editor (Blueprints); use placeholders for visuals.

---

## 1. Rifles (Two Types Only)

| Requirement | Implementation |
|-------------|----------------|
| **Rifle #1** | Shoots bullets, **10 damage** each. Bullets use **physics** (e.g. Projectile Movement component). |
| **Rifle #2** | Shoots bullets, **100 damage** each. Same physics-based bullets. |
| **Pickup** | Player **overlaps** rifle → picks it up. |
| **Switch** | If player has both rifles: **Tab** switches between them. Switch by **visibility** of rifle mesh on character (no spawn/destroy). |
| **Auto-switch** | If player already has a rifle and picks up another → **automatically switch** to the newly picked rifle. |
| **Initial ammo** | Each rifle starts with **5 bullets in magazine** when picked up. |
| **Empty fire** | If player tries to fire with 0 bullets → print **"No bullets!"** (e.g. to screen or log). |

**Simplification vs current project:**
- Reduce to **2 rifle types** only (e.g. Rifle1 = 10 dmg, Rifle2 = 100 dmg). You can base them on existing `BP_Weapon_Master` → children `BP_Rifle_1` and `BP_Rifle_2`.
- Use **one enum** for rifle type (e.g. `E_RifleType`: Rifle1, Rifle2) instead of multiple enums if that simplifies.
- **Projectiles:** Keep physics (e.g. from `BP_Projectiles_Master`). Two projectile BPs or one with damage set by weapon (e.g. 10 vs 100).

**Visual:** Rifle #1 and its bullets = **white**. Rifle #2 and its bullets = **red**.

---

## 2. Magazines

| Requirement | Implementation |
|-------------|----------------|
| **Magazine for Rifle #1** | Contains **10–20 bullets** (random when placed in level). |
| **Magazine for Rifle #2** | Contains **5–10 bullets** (random when placed). |
| **Max ammo per rifle** | Each rifle can hold **max 50 bullets** total. |
| **Pickup** | Same as rifles: **overlap** to pick up. |
| **Restriction** | Player **cannot** pick up a magazine if they **do not have** the matching rifle; magazine stays in place. |
| **Visual** | Magazine type 1 = **white**, type 2 = **red**. |

**Simplification:**
- Two magazine pickup types: `BP_Pickup_Magazine_Rifle1`, `BP_Pickup_Magazine_Rifle2` (can inherit from one `BP_Pickup_Magazine_Master`).
- On BeginPlay: set bullet count by **random range** (10–20 or 5–10). On overlap: if player has matching rifle and room for ammo, add bullets (capped at 50).

---

## 3. Guards (Replace Zombie AI)

| Requirement | Implementation |
|-------------|----------------|
| **Two guards** | Guard A: **100 HP**. Guard B: **200 HP**. |
| **Patrol** | Each guard moves in a **loop between several points** (spline or array of actors). |
| **Detection** | When player is **near** (e.g. overlap or distance), guard **turns toward player**. |
| **First 3 seconds** | Guard only **tracks** player (rotates toward), does not move toward. |
| **After 3 seconds** | If player still in area → guard **moves toward player**. If player left → guard **returns to patrol**. |
| **After 7 seconds chase** | If guard has not reached player → **give up** and return to patrol. |
| **Reach player** | If guard **touches** player → **game over**: print message in **red for 30 seconds**, then game ends (or stays on screen). |
| **Player hits guard** | Print guard’s **current health** in **green for 5 seconds**. |
| **Walls** | **Line of sight:** If there is a wall between guard and player, guard **does not see** player. If wall between player and guard, player **cannot damage** guard (e.g. line trace for hit and for visibility). |

**Simplification:**
- Replace or repurpose zombie with **Guard**: e.g. `BP_Guard` (base) and `BP_Guard_100HP`, `BP_Guard_200HP`, or one BP with a variable `MaxHealth` (100 / 200).
- Use **Behavior Tree** or **state machine** in Blueprint: Patrol → Detect → Track (3 s) → Chase (up to 7 s) → Return to Patrol or Game Over on contact.
- **Line traces** for: (1) guard seeing player (no wall in between), (2) projectile/hit check (no wall between player and guard).

---

## 4. Level / Game Start

| Requirement | Implementation |
|-------------|----------------|
| **Player start** | **No weapon** at start. |
| **Placed in level** | **2 rifles** (one of each type). **10 magazines** total: positions and **magazine type + bullet count** per pickup are **random** (within 10–20 and 5–10). |
| **Space** | Rifles and magazines in **accessible** areas (no unreachable spots). |

**Simplification:**
- One main level (e.g. keep `Lvl_FirstPerson` or duplicate and simplify). Place 2 rifle pickups, 10 magazine pickups (use a small Blueprint or logic to randomize type and count at BeginPlay if needed).
- Add **walls** so that guard vision and shooting rules (wall blocks both) can be tested.

---

## 5. Game Rules

| Requirement | Implementation |
|-------------|----------------|
| **Win** | **Kill both guards** to win. Show win message. |
| **Lose** | Guard touches player → game over, red message for 30 seconds. |

---

## 6. Simplified Asset List (Target)

Use this to trim and align the project.

### Weapons
- `BP_Weapon_Master` (base; logic for ammo, fire, visibility switch).
- `BP_Rifle_1` (child): damage 10, white, 5 rounds in mag on pickup, max 50.
- `BP_Rifle_2` (child): damage 100, red, 5 rounds in mag on pickup, max 50.
- Enum: `E_RifleType` (Rifle1, Rifle2) if needed.

### Projectiles
- `BP_Projectile_Rifle1` (10 damage, white) and `BP_Projectile_Rifle2` (100 damage, red), or one BP with damage/color set by shooter.

### Pickups
- `BP_WeaponPickup` (base) → `BP_WeaponPickup_Rifle1`, `BP_WeaponPickup_Rifle2`.
- `BP_Pickup_Magazine_Master` (base) → `BP_Pickup_Magazine_Rifle1` (10–20 bullets), `BP_Pickup_Magazine_Rifle2` (5–10 bullets).

### Guards
- `BP_Guard` (or `BP_Guard_Master`): health, patrol, detect, track 3 s, chase 7 s, return/game over.
- Two instances in level: 100 HP and 200 HP.

### Character / Input
- Keep `BP_FirstPersonCharacter`: weapon visibility (two rifle meshes or one mesh with materials), Tab to switch, overlap for pickup.
- Input: keep **Tab** for weapon switch; keep Fire, Reload if needed; overlap for pickup (no extra key if using overlap).

### UI / Messages
- **"No bullets!"** when firing with empty magazine.
- Guard health when hit: **green, 5 seconds**.
- Game over when touched by guard: **red, 30 seconds**.
- Win when both guards dead.

---

## 7. Architecture (Modularity & Scalability)

- **Inheritance:** Rifle1/Rifle2 from `BP_Weapon_Master`; magazine pickups from `BP_Pickup_Magazine_Master`; guards from one `BP_Guard`.
- **Communication:** Use **Event Dispatchers** or **Blueprint Interfaces** (e.g. damage to guard, game over, win) so that character, guards, and game mode stay decoupled.
- **Data:** Put numbers (damage 10/100, mag 5, max 50, 10–20, 5–10, 100/200 HP, 3 s / 7 s) in **variables or a Data Asset** so adding a “Rifle #3” later is mostly data + one child BP.
- **Naming:** Clear names (e.g. `BP_Rifle_1`, `BP_Guard_100HP`, `E_RifleType`).

---

## 8. Implementation Checklist (Editor)

- [ ] **Rifles:** Two rifle BPs (Rifle1 = 10 dmg white, Rifle2 = 100 dmg red). Physics projectiles. Initial 5 rounds, max 50. "No bullets!" on empty fire.
- [ ] **Switch:** Tab switches visibility between two rifle meshes on character. Picking second rifle auto-switches to it.
- [ ] **Magazines:** Two magazine pickup types; random 10–20 / 5–10 bullets; pickup only if player has matching rifle; white/red.
- [ ] **Guards:** Two guards (100 HP, 200 HP). Patrol loop. Detect → track 3 s → chase up to 7 s → return or game over. On contact: game over, red text 30 s. On hit: print health green 5 s.
- [ ] **Walls:** Line trace for guard vision and for bullet hit so walls block both.
- [ ] **Level:** Player starts unarmed. Place 2 rifles, 10 magazines (random type and count). Walls for LOS tests.
- [ ] **Win/Lose:** Win = both guards dead. Lose = guard touched player.

After this, the project is simplified to match the assignment spec and remains modular for future changes (e.g. more rifles).
