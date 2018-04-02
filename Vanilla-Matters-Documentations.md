## Usage
The available default properties can be edited superficially from the UnrealEd. Otherwise they're completely available for modification right inside the source code.

## Vanilla Matters Default Properties
All Vanilla Matters exclusive properties come with the "**VM_**" prefix for identification. This prefix will not be included below.
### DeusExPlayer
- **fp\<topic\>**: These properties decide the FP rates for the Forward Pressure mechanics.  
*Note:* Cutscene conversations still use fpConversation, but add it twice, so the rate is always double of what's set.  
*Note:* Damage/Heal/Energy/Recharge/SPAwarded rates are handled per point. Traveling rate is per 16 Unreal Units (1 foot). Utility is per 1% for lockpicking/bypassing, and 1 second time budget for hacking. The rest is per instance.
- **fp\<topic\>Bonus**: These decide the bonus FP rates that scale with the game difficulty, they're to be divided by the CombatDifficulty multiplier (1.0 on Easy; 1.5 on Medium; 2.0 on Hard; 4.0 on Realistic).
- **SaveCostBase**: The base cost of the Save Cost mechanics.
- **SaveCostFP**: The scaling cost for when Forward Pressure is also turned on.

### DeusExWeapon
- **ShotCount[4]**: Decides how many shots come out per round fired, used for shotguns and alikes. Has 4 slots for the 4 weapon skill levels, 0 for untrained, 1 for trained, etc.
- **bSlowWithShotCount**: Decides if the weapon firing rate scales with how many shots it fires. Currently used for Flamethrower and Assault Rifle.  
*Formula:* Default firing speed * ShotCount.
- **SpreadHorWithShotCount** and **SpreadVerWithShotCount**: Spreads the shots if the count is above one. Vanilla already has spread but relies on accuracy, meaning high accuracy would cram all the shots into one place. If set to 0, uses only vanilla formula.  
*Note:* Only affects projectile weapons.  
*Formula:* Vanilla spread * ShotCount * Spread mult.
- **ShotBreaksStuff[4]**: Makes projectiles break movers (doors or lids) on contact. Has 4 slots for 4 weapon skill levels. If set to 0 the weapon deals no damage to movers.  
*Note:* Affect mostly projectile weapons, as trace weapon already do this, however the property can be used to augment trace weapons.
- **HeadshotMult[4]**: Additional headshot multiplier. Default headshot mult is x8 for most weapons. So for example, set this to 0.25 means headshots do x10, but -0.25 means x6.
- **modTimerMax**: The base time it takes for laser or scope mod to zone into 100% accuracy.
*Formula:* modTimerMax * CombatDifficulty.

### DeusExAmmo
- **IgnitesOnHit**: Decides if this ammo sets people on fire. The value is to set at which weapon skill level the ammo starts to do it. 0 is untrained, 1 is trained, etc.

### DeusExProjectile
- **bOverridesDamage**: If true then this projectile's damage property will override whatever weapon it's shot from, and be displayed on the weapon info window.
- **bBreaksGlass**: Breaks through glass windows (movers that are BreakableGlass) if true.

### AugmentationManager
- **energyMult**: The base energy mult for energy draining rate. Defaults to 100%. Is later modified by AugPower (Power Circulator).

### Augmentation
- **EnergyRateAddition[4]**: The energy rate in addition to the base rate. Added flat. Has 4 slots for 4 aug levels.

### Specific Augs
### AugDefense
- **defenseBaseCost**: The detonation cost that scales with distance. By base it means the cost will be for a distance equal to the maximum range of the first level.
- **defenseWeaponBaseDelay**: The delay before a weapon detonation that scales with distance. By base it means the same as above.
- **defenseWeaponDamageMult**: The multiplier for the damage that a weapon detonation does.  
*Note:* Weapon detonation damage formula: Number of rounds in clip * Damage of each shot (HitDamage) * Number of shots/pellets each round has * Damage multiplier.
### AugMuscle
- **muscleCost**: Since AugMuscle does not have a stable cost, this property basically holds the base cost that scales with weight and powerthrow.  
*Note:* Energy rate formula: ( Decoration's Mass / 50 ) * muscleCost. Powerthrow cost is basically that number.

### Skill
- **SwimmingLevelValues[4]**: SkillSwimming is removed so this is how we hold the swimming skill level values.

### ChargedPickup
- **bQuiet**: Decides if the LoopSound is added to Ambient, does not mute activation/deactivation sound.
- **bDraining**: Decides if the charged pickup drains over time like in vanilla. If it doesn't drain, use a different formula for charge calculation.  
*Note:* Draining rate is modified to represent duration better. 10 points of charge is 1 second.  
*Draining charge formula:* Charge * ( 2 - SkillEnviron level value ).  
*Non-draining charge formula:* Charge / SkillEnviron level value. Currently used and intended only for Ballistic Armor.
- **DamageResistance**: Holds the damage resistance value. Does not do anything on its own, requires specific code in DeusExPlayer's DXReduceDamage function to have any use. Currently used for Ballistic Armor and Hazmat Suit.

## Vanilla Matters Side Branch Properties
This branch inherits all properties from the main branch unless stated otherwise.
### AutoTurret
- **panAngle**: Partially decides the panning speed and cone of the turret.
- **panPeriod**: Partially decides the total time it takes to pan from one side to another and back.
- **panBeepDelay**: The interval between beeps.