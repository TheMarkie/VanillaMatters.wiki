## Overview
- The initial hacking/breaking in process is unchanged.  
&nbsp;
- After the initial hacking process, the player's "**time budget**" (time before detection) goes into **idle mode**. When in **idle mode**, the **time budget** drains incredibly slowly (10% of normal rate).
  - _Minor actions_ like using the cameras or reading emails do not affect the drain rate.
  - **Major actions** like toggling cameras, manipulating doors, or controlling turrets **now cost "time"**.  
&nbsp;
- "**Time cost**" drains off the time budget incredibly fast, the more actions being taken while time cost is being drained off, the faster it drains.
- A major action will not cost time twice. You can cycle between turret modes and it will only drain the cost once.
  - Does not carry over to future hacking sessions.
- Time cost is culmulative, and the amount drained is independent of how fast it drains.
- The player is detected and punished as normal if they run out of time.  
&nbsp;
- Available time budget is 7/14/28 seconds, depends on [**Computer** skill](https://github.com/TheMarkie/VanillaMatters/wiki/VM-Skill#computer).
- You are shown how much time you have left.
- Time budget requires 15 minutes to recharge from nothing to full, no matter how big.
  - The remaining time budget before logout is saved and regenerated from there.

## Time Costs
- 5 seconds: disabling/enabling cameras, unlocking/locking/opening/closing doors.
- 7.5 seconds: special options, cycling turret states.
- When draining money from ATMs, time cost scales with amount drained.
  - Formula: Amount of credits / 50.