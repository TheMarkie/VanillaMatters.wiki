## Overview
- All weapon skills have been reorganized to cover different sets of weapons.
- Some skills have merged together to cover multiple fields of effects.
- All skill costs have been rescaled to adapt to their new changes.  
&nbsp;
- Skill tooltips have been overhauled to display bonus values previously hidden or correct misleading info.

## Individual Skills
## [Skill Name]
*[Brief description]*
- **Covers:** [Affected things]
- **Cost:** [Trained], [Advanced], [Master]  
&nbsp;
- [Notes]  

## Weapon Skills
Below are bonuses that all weapon skills give:
- Vanilla bonuses:
  - Damage: +20/50/100%.
  - Acccuracy: +5/12.5/25%.
  - Reload time: -10/25/50%.
- VM-specific bonuses (apply to guns only):
  - Stabilization time: -20/50/100%.
  - Recoil recovery: +10/25/50%.

### Weapons: Ballistic
*Standard skill for a general set of weapons.*
- **Covers:** Pistol, Assault Rifle, Assault Shotgun, Sawed-off Shotgun.
- **Cost:** 1575, 3150, 5250.

### Weapons: Precision
*Specialized skill for weapons that require precisive aim.*
- **Covers:** Stealth Pistol, Mini-Crossbow, Sniper Rifle.
- **Cost:** 1575, 3150, 5250.

### Weapons: Destructive
*A merge between Weapons: Heavy and Demolition.*
- **Covers:** PS20, LAW, GEP Gun, Flamethrower, Plasma Rifle, grenades, grenade disarming.
- **Cost:** 1575, 3150, 5250.  
&nbsp;
- Safety margin for disarming grenades rescaled from 1/2/5/10 to 1/1.8/3/5 seconds.
- Now increases gas grenade max stun duration by 20/50/100%.

### Weapons Low-Tech
*Still mostly the same.*
- **Covers:** All melee weapons, Pepper Gun, Throwing Knives.
- **Cost:** 1350, 2700, 4500.  
&nbsp;
- Now increases prod and pepper spray stun duration by 20/50/100%.

### Environmental Training
*Merged with Swimming.*
- **Covers:** Ballistic Armor, Hazmat Suit, Rebreather, Tech Goggles, Adaptive Armor, Swimming.
- **Cost:** 900, 1800, 3000.  
&nbsp;
- Rebreather duration rescaled from 50/66.67/200 to 30/37.5/45/60 seconds.
- Hazmat Suit, Adaptive Armor duration rescaled from 12.5/16.67/25/50 to 15/18.75/22.5/30 seconds.
- Tech Goggles duration rescaled from 12.5/16.67/25/50 to 30/37.5/45/60 seconds.
- Tech Goggles perks:
  - ADVANCED: Unlocks infravision.
  - MASTER: Unlocks short range sonar imaging.  
&nbsp;
- Now gives a flat lung capacity bonus of 5/10/15 seconds.

### Medicine
*Now covers bioelectric cells.*
- **Covers:** Medkits, Bio-electric Cells.
- **Cost:** 1125, 2250, 3750.  
&nbsp;
- Medkit heal amount rescaled from 30/60/75/90 to 35/55/85/125 points.
- Bio-electric cell recharge amount rescaled from 25 to 15/25/40/60 points.

### Lockpicking
*Less effective but much cheaper.*
- **Covers:** Lockpicking.
- **Cost:** 900, 1800, 3000.  
&nbsp;
- Unlock amount rescaled from 10/25/40/75 to 7.5/10/20/40%.

### Electronics
*Less effective but much cheaper.*
- **Covers:** Bypassing.
- **Cost:** 900, 1800, 3000.  
&nbsp;
- Bypass amount rescaled from 10/25/40/75 to 7.5/10/20/40%.

### Computer
*Bit more expensive due to the new hacking rework!*
- **Covers:** Hacking.
- **Cost:** 900, 1800, 3000.  
&nbsp;
- [**Hacking Rework**](https://github.com/TheMarkie/VanillaMatters/wiki/VM-Hacking-Mechanics)
- Available hacking time rescaled from 15/30/60 seconds to 7/14/28 seconds.

## Bugfixes
- A bug where Weapons: Pistol always starts at Trained (it doesn't exist anymore lol).