# 🔎 **Astro Scout**

![Map: gm_atomic. AstroScout in-game](assets/astroscout/poster.jpg)

**Astro Scout** — powerful and heavy unit. Has accurate laser, heavy arm with very sharp claws and can use Berserk Mode  

## 🎞️ **How to use it in game?**

Copy code in [🌟 StarfallEx](https://github.com/thegrb93/StarfallEx) editor and paste chip  
```lua
--@include https://github.com/AstricUnion/Astro/releases/download/1.0.0/astroscout.lua as astroscout
require("astroscout")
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
* LMB - Fast [👊 Punch](#punch)
* RMB - Powerful swing with [🔪 Claws](#claws)
* MMB - [🛡️ Block](#block) to reflect damage
* G - [⚡️ Dash](#dash) with swing. The longer press - the farther dash
* R - [💥 Laser](#laser). With it you can reach the most small targets
* F - [𒉭 Berserk](#berserk), to get power in difficult time

## 🪄 **Features**

**AstroScout** has 6500 HP

### 👊 Punch

Just a **punch** with right hand.  
Deals 350 damage  

#### Demo
![Punch in-game](assets/astroscout/punch.gif)

### 🔪 Claws

Right hand swings with very sharp **claws**  
Deals 600 damage. Claws will heal you for 15% of damage  

#### Demo
![Claws in-game](assets/astroscout/swing.gif)

### 🛡️ Block

You can block from attacks. This will absorb 60% of damage, and convert energy of all damage in Berserk (120% from dealed damage)  

#### Demo
![Block in-game](assets/astroscout/block.gif)

### ⚡️ Dash

You will **dash** forward until you reach the target. Swinging vigorously will strike your target and deal 1200 damage
The distance is between 4000 and 6000 units and is controlled by the duration of the press  

#### Demo
![Dash in-game](assets/astroscout/dash.gif)

### 💥 Laser

To accuratly burn your enemies, you can use **laser**.
Laser hits 20 damage to all targets in radius 24 units at laser end.
But be quickly, laser has energy for only 6 seconds

#### Demo
![Laser in-game](assets/astroscout/laser.gif)

### 𒉭 Berserk

When you receive 3200 damage, and should attack - activate **Berserk**
Berserk gives you multipliers to *damage* (150%), *speed* (120%) and *attack radius* (120%)

#### Demo
![Berserk in-game](assets/astroscout/berserk.gif)


***

`AstroScout, designed by Ratyuha`
