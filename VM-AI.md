## AI Overhaul
Behaviors related to detection, search and combat have been overhauled to be more believable and fun. This overhaul is also to accomodate the new [**Thief-like stealth mechanics**](https://github.com/TheMarkie/VanillaMatters/wiki/VM-Stealth).  
**NOTE:** *All changes below apply for **all** AI characters, but they're more relevant to enemy AI so they'll be worded like so.*
- **Enemies no longer automatically know where you are** when they're attacked. They try to guess the direction the attack comes from and search there.
- **Enemies now communicate more believably between each other**. They no longer automatically know where you are when they see an alarmed ally (of them).
  - They now try to "conclude" if there's an enemy (usually you) nearby and go search where the panicking ally last saw the threat.
- **Enemies now pick better locations to search**. Previously they would pick quite nonsensical or random locations that mostly led to nowhere and would cause more confusion than tension.
  - Now they base the initial location based on the "guessed" origin of the disturbance, or the last seen location of a threat. Then they expand from there.
- Enemies no longer ignore unconscious bodies.