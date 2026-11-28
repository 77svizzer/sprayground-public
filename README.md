# SPRAYGROUND

Offline tactical FPS for Windows 10/11 x64, now powered by **Unreal Engine 5.8** (Lumen, Virtual Shadow Maps, DirectX 12).

This is the public distribution repository. It contains game releases, screenshots, and player documentation. The source code, private development files, and working assets stay in a separate private repository owned by the developer.

## What is new in 1.1.0

- **Unreal Engine 5.8 Engine Migration**: Native C++ gameplay with Lumen Global Illumination, SkyAtmosphere, Volumetric Fog, and Virtual Shadow Maps.
- **5v5 Competitive Defusal**: Freeze/Buy phase (15s), active round timer (1:55), Site A and Site B bomb plant zones, 40s C4 fuse countdown, 5s/10s defusal, and halftime side swap.
- **Full Weapon Arsenal & Ballistics**: Assault Rifle (AK-47), Sniper Rifle (AWP with 4x scope), Tactical SMG (MP5), Desert Deagle, Tactical Pistol, Tactical Knife, and C4 Explosive — with full-auto fire loops, weapon-specific recoil spray curves, skeletal bone hitboxes, armor penetration, and wallbang surface penetration.
- **Tactical Utilities**: Smoke, Flashbang, HE Grenade, and Incendiary projectiles.
- **Economy & Buy Menu (`B`)**: Progressive loss-bonus streak, kill rewards, Kevlar + Helmet, Defuse Kit, and utility purchases.
- **Weapon Skins (`K`) & Inspect (`F`)**: 7 PBR finishes (Standard Issue, Damascus Steel, Desert Operator, Urban Slate, Titanium Elite, Forest Tactical, Carbon Fiber).
- **Procedural Audio**: Real-time synthesized gunshots, reloads, headshot pings, footsteps, and C4 alerts.

## Screenshots (v1.1.0)

### Gameplay & Tactical HUD
![Gameplay and HUD](screenshots/01_gameplay_hud.png)

### Buy Menu (`B`)
![Tactical Buy Menu](screenshots/02_buy_menu.png)

### 5v5 Match Scoreboard (`Tab`)
![Match Scoreboard](screenshots/04_scoreboard.png)

## Download

Open [Releases](https://github.com/77svizzer/sprayground-public/releases/latest) and choose:

- `Sprayground-1.1.0-Windows-x64.zip` — portable Unreal Engine 5.8 Shipping build; extract and run `SpraygroundUE.exe`.
- `SHA256SUMS.txt` — SHA-256 checksum.

No Python, Visual Studio, Unreal Editor, source checkout, or internet connection is required to play. Windows 10/11 x64 with DirectX 12 is required.

## Controls

- **WASD / Mouse**: Move / Aim
- **Space / Ctrl / Shift**: Jump / Crouch / Quiet Walk
- **1 / 2 / 3 / 4**: Primary / Secondary / Knife / C4
- **LMB / RMB**: Fire (or Knife slash) / Scope Zoom (AWP) or Heavy Knife stab
- **R**: Reload
- **E (hold)**: Plant C4 on Site A/B or Defuse C4
- **B**: Open / Close Buy Menu (`1`–`7` quick buy)
- **Tab (hold)**: Match Scoreboard
- **F**: Inspect Weapon
- **K**: Equip Next Owned Skin
- **T**: Switch Team & Restart Match

## License

See [LICENSE](LICENSE). Issues and feature suggestions are welcome, but copying, reselling, or redistributing the game outside an official release requires permission.
