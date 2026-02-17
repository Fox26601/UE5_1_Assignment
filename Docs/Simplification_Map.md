# Simplification Map: Current → Assignment Spec

Quick reference for what to keep, rename, or add in the Editor.

## Weapons

| Current | Action | Target |
|---------|--------|--------|
| `BP_Weapon_Master` | **Keep** as base | Base for both rifles |
| `BP_Assault_Rifle` | **Rename/repurpose** | → `BP_Rifle_1` (10 dmg, white, 5 mag, max 50) |
| `BP_Pistols` | **Rename/repurpose** | → `BP_Rifle_2` (100 dmg, red, 5 mag, max 50) |
| `Enum_WeaponName` | **Simplify** | Use only 2 values or replace with `E_RifleType` (Rifle1, Rifle2) |
| `Enum_WeaponClass`, `Enum_WeaponType`, `Enum_FireMode` | Remove or fold into one enum if not needed |

## Projectiles

| Current | Action | Target |
|---------|--------|--------|
| `BP_Projectiles_Master` | **Keep** as base (physics) | Base |
| `BP_Projectile_Assault_Rifle` | **Repurpose** | → `BP_Projectile_Rifle1` (10 dmg, white) |
| `BP_Projectile_Pistol` | **Repurpose** | → `BP_Projectile_Rifle2` (100 dmg, red) |

## Pickups

| Current | Action | Target |
|---------|--------|--------|
| `BP_WeaponPickup` | **Keep** | Base for rifle pickups |
| `BP_Assault_Rifle_WeaponPickup` | **Repurpose** | → `BP_WeaponPickup_Rifle1` |
| `BP_Pistols_WeaponPickup` | **Repurpose** | → `BP_WeaponPickup_Rifle2` |
| `BP_Pickup_Master` | **Keep** | Base for magazines |
| `BP_Pickup_Ammo`, `BP_Pickup_Ammo_Assault_Rifle`, `BP_Pickup_Ammo_Pistol` | **Simplify** | → `BP_Pickup_Magazine_Rifle1` (10–20 rand), `BP_Pickup_Magazine_Rifle2` (5–10 rand) |

## AI (Guards)

| Current | Action | Target |
|---------|--------|--------|
| `Characters/Zombie/BP_Zombie` | **Replace or duplicate & repurpose** | → `BP_Guard` (patrol, 3s track, 7s chase, 100/200 HP) |
| `EAIState` | **Adapt** | States: Patrol, Track, Chase, ReturnToPatrol, (Dead) |

## Character & Input

| Current | Action |
|---------|--------|
| `BP_FirstPersonCharacter` | Add: two rifle mesh slots (or one mesh + materials), switch by **visibility** on Tab; overlap pickup; "No bullets!" when firing empty. |
| Input `IA_WeaponSwitch` | Bind to **Tab**. |
| Input `IA_Reload` | Optional (spec does not require reload key; can use same overlap/magazine logic). |

## Level

| Current | Action |
|---------|--------|
| `Lvl_FirstPerson` | Use or duplicate: place **2 rifles** (1 of each), **10 magazines** (random type + count), **2 guards** (100 HP, 200 HP), **walls** for LOS. Player starts with **no weapon**. |

## UI

| Current | Action |
|---------|--------|
| `UI_Main` | Use for: "No bullets!", guard health (green 5s), game over (red 30s), win message. |

## Optional Cleanup (to simplify project)

- Remove or hide unused: extra Mannequins/AnimStarterPack content not used by first-person or guards.
- Keep: FirstPerson Blueprints, _Main/Weapons (simplified), _Main/Projectiles, _Main/Pickups, _Main/Interfaces, _Main/Widget, Input Actions.
- Guards: can live under `Content/_Main/Guards` or `Content/Characters/Guards` for clarity.
