The player has three different resources that need to be managed during combat. These are health, stamina, and mana. Attacking an enemy reduces stamina and/or mana, and receiving damage reduces health. Resources will regenerate slowly over time, but not while the player is dodging or sprinting. There is a 1-second window after performing these actions before regeneration will start again.

The player can attack enemies with their right or left hand weapons by pushing the corresponding shoulder buttons. They can also dodge to evade enemy attacks. While dodging, there is a brief window in which the player is invulnerable. The player can also hold the dodge button down to start sprinting, which allows them to move quickly but at the cost of being more vulnerable.

The player can lock on to targets by clicking the right thumbstick. While locked on, the player will always face towards the enemy, unless they are sprinting. The camera will also move to make sure the target is always visible. The player can change their target while locked on by moving the right thumbstick in the direction of the desired target.

## Attack Types
Weapons have a standard light and heavy attack. Light attacks are faster but do less damage, and heavy attacks are slower with more damage. The different attacks can also differ in their range, spread, and effects. For instance, the light [[Blazing Gemstone]] attack will strike in front of the player with fire. The heavy attack will throw a fireball that has a chance to ignite anything it hits.

There are also 2 special attacks for each weapon that can be unlocked in the game. Holding the light or heavy attack buttons will do a special attack, which can have a number of unique effects, some of which can effect the player. The first special Blazing Gemstone attack will engulf the player in flames, increasing outgoing damage for 60 seconds. The second special attack will create an expanding ring of fire that ignites everything around the player.

In general, the special attacks match up with the regular attacks. In the case of the Blazing Gemstone, the light attack button performs a melee or personal effect, and the heavy attack button performs a ranged effect that can ignite things.

### Chaining
Attacks from the left and right handed weapons will chain together when timed correctly, leading to an uninterrupted attack movement. Chained attacks are also slightly faster to perform. Switching weapons, performing special attacks, or mistiming the next attack will interrupt the chain, with the player returning to a rest state before the next attack can be performed.

The player has several distinct poses that can be mirrored. An attack with a weapon will start at one pose and end at another (possibly the same). To chain the animations together, the game only needs to make sure that the beginning pose of the next animation is the same as the ending pose of the previous one. Because the left and right handed animations are mirrored, the system should only need a few poses in order to look seamless. Example poses include:

- Left arm pointed forward, right arm behind and upward
- Right arm pointed forward, left arm behind an upward
- Both arms forward and down, legs bent
- Legs close together, right and left arms down and spread outward, body at right angle to target

### Combos
The player can attack with the right and left handed weapons at the same time, which will do a combo attack. For each set of two weapons, there are 4 combo attacks: light-light, light-heavy, heavy-light, and heavy-heavy. In general, combo attacks directly combine the effects of both weapons. However, in some cases, the combo can produce a unique effect.

One example of a unique effect is the combination of the [[Runed Mace]] and the [[Sacred Shield]]. A heavy attack with both will cause the player to strike the shield with the mace, knocking back any enemies around the player. This does not damage the enemies, but can be great for crowd control.

Special attacks cannot be part of combos, and control-wise a combo takes precedence over a special. This means that if the player presses both light attack buttons but continues to hold only one, they will do a combo rather than a special attack.

## Enemy Attacks
Enemies have a windup animation before they attack. Different attacks have different windups, and some windups are longer than others. The shortest windup should correspond to the average human reaction time, about 0.2 seconds. After the attack is performed, there is also a short recovery animation. The recovery animation usually allows the player to safely attack the enemy if they successfully dodged its attack.

Some enemies are invulnerable until certain conditions are met, or they won't give the player a chance to attack them. In these cases, it will be made absolutely clear that the player won't be able to damage the enemy. This can be communicated with animation or material changes, or by causing the player's attacks to rebound in a characteristic way. Likewise, if an enemy is particularly vulnerable to a certain attack, or is otherwise in a vulnerable state, it should be clear to the player that they should strike.

### Avoiding Damage
Dodging is a key mechanic in The Estate. It is the best way to avoid being hit by enemies, and will require good timing and perception to master.

When an enemy attacks, there is a certain window in which the attack will damage the player. Usually this is when the damage animation makes contact with the player character. If the player presses the dodge button at the right time, they will completely avoid damage from the attack. If the dodge is mistimed but still close (a partial dodge), the player will take a small amount of damage. A completely mistimed dodge will result in full damage taken, and can stagger the player.

A dodge consists of three sections. The first is the startup, when the player starts to move. The second is the dodge itself, during which the player is invulnerable. The third is the recovery, where the player stops and returns to a rest state. Dividing it up like this provides a cooldown period between subsequent dodges, so the player cannot abuse the invulnerability.

The sacred shield can also be used to avoid damage. If the shield button is pressed at the right time during an enemy's attack animation, their attack will be parried. This will leave the enemy vulnerable for a few seconds, enough time for the player to attack. If the player simply holds the shield button, they won't take damage, but the enemy will continue to attack.

The sacred shield will also not protect the player from additional effects of an attack. For instance, some larger enemies can knock the player to the ground with powerful attacks. The shield will stop the player from being damaged, but they will still be knocked down.

The biggest advantage of using the shield over dodging is that it provides lasting protection. The player is only invulnerable during a certain part of a dodge. The shield can be held for as long as the player wants, though it will reduce stamina every time an attack is blocked.

## Drops
Low-level enemies have a chance of dropping essences when defeated. If a player touches these essences, they will immediately restore some of their resources. There is a higher chance of an essence dropping if the player is low on the corresponding resource.

All enemies drop pale souls when defeated, and these are immediately collected by the player. These pale souls are used to purchase equipment upgrades.

Higher-level enemies have a guaranteed drop when they are defeated, usually a lucid soul. These are used to unlock special attacks.

Bosses will drop a piece of equipment when defeated. Major bosses will always drop weapons, while minor bosses will drop armor.