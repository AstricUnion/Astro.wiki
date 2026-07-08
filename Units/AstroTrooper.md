# 🪖 **Astro Trooper**

![Map: gm_asheville. AstroTrooper in-game](https://github.com/AstricUnion/Astro/raw/main/assets/astrotrooper/poster.jpg?raw=true)

**Astro Trooper** — a small soldier who excels in combat in confined spaces! It's armament includes 2 plasma weapons with the ability to use a WARP-Dash.

## 🎞️ **How to use it in game?**

Copy code in [🌟 StarfallEx](https://github.com/thegrb93/StarfallEx) editor and paste chip  
```lua
--@include https://github.com/AstricUnion/Astro/releases/download/test/astrotrooper.lua as astrotrooper
require("astrotrooper")
```
> [!IMPORTANT]
> You may need the following server permissions:  
> `sf_props_burstmax 4` or more  
> `sf_props_max 4` or `sf_props_max -1`  
> `sf_timebuffer 0.005` or more  

> [!TIP]
> This chip can bypass some permissions with [WireMod](https://github.com/wiremod/wire)  
> It will be default, if you have permissions:  
> `entities.applyDamage`  
> `game.blastDamage`

## ⌨️ **Controls**

* WASD - Movement
* Shift and Space - Move Down or Up
* CTRL - Sprint
* LMB - [🔫 Blasters](#blasters) fire
* RMB - [✨ WARP-Dash](#warp-dash). The longer press - the farther dash

## 🪄 **Features**

**AstroTrooper** has 1000 HP

### 🔫 Blasters

There's two **blasters**, every has 4 ammo and projectile 60 damage  
Every blaster has 400 HP  
Blaster can be used after destroying, by E

<details>
<summary>Demo</summary>

![Blasters in-game](https://github.com/AstricUnion/Astro/blob/main/assets/astrotrooper/blaster.gif?raw=true)

</details>

### ✨ WARP-Dash

Every tick deals by 25 damage to all targets towards dash  
The distance is between 2000 and 4000 units and is controlled by the duration of the press  
Can pass through walls

<details>
<summary>Demo</summary>

![WARP-Dash in-game](https://github.com/AstricUnion/Astro/blob/main/assets/astrotrooper/dash.gif?raw=true)
![WARP-Dash in-game from thirdperson](https://github.com/AstricUnion/Astro/blob/main/assets/astrotrooper/dash_thirdperson.gif?raw=true)

</details>

***

`AstroTrooper, designed by Ratyuha`
