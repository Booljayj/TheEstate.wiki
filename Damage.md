## Damage Types
There are 6 different types of damage in The Estate, which relate to the 6 different weapons the player can use. When attacking with any weapon, it inflicts the respective damage type to any enemy it hits.

- Slashing (Sword)
- Blunt (Mace)
- Holy (Shield)
- Fire (Fire Gem)
- Ice (Ice Gem)
- Lightning (Lightning Gem)

## Resistances
Enemies have resistances to each of the damage types. It determines how much they are effected by them. Resistances range from %90 (highly ineffective) to -20% (highly effective). Resistances are always in increments of %10, to simplify calculations.

| Resistance | Damage Taken |
|:-----------|:-------------|
| 90% | 10% |
| 80% | 20% |
| 50% | 50% |
| 20% | 80% |
| 10% | 90% |
| 0% | 100% |
| -10% | 110% |
| -20% | 120% |

The resistances an enemy has can change depending on what state the enemy is in. For instance, a mummy is vulnerable to slashing damage but resistant to blunt damage. However, if fire is used, it will turn the mummy into a skeleton, which is vulnerable to blunt damage but resistant to slashing. Bosses use this to great effect, since they have many states they can go between. The [[Chimera]] in particular will change its resistances based on how often a weapon has been used against it. At the start of the fight it will have 0% fire resistance, but attacking it with fire will eventually cause its fire resistance to reach 90%.

No enemy has 100% resistance to any particular weapon. This ensures that no matter what weapons the player has access to, they are always able to combat an enemy (although without the right weapons it will be much harder). Some enemies are invulnerable for a short time, but this is different from resistance. Invulnerable enemies cannot be harmed by any damage type.