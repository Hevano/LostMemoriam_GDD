## Health Bars

The player has 3 health bars. When one health bar is depleted (by damage taken from enemies), they receive a trauma. Damage from one health bar does not transfer over to another, so a powerful attack can do at most 1 health bar of damage. If all 3 health bars are depleted, player dies and respawns at the last [rest stop](../exploration/rooms/rest-stops.md). 

Resting at a [rest stop](../exploration/rooms/rest-stops.md) refills all health bars.

### Health Amounts
Incoming damage is relatively high i.e. 2-4 hits will deplete a healthbar. If base health is 100 per bar, basic enemy attacks should deal ~30 damage

## Trauma

Each trauma is a temporary [stat penalty](./character-stats.md#stat-bonuses-and-penalties) that lasts until the player dies, or rests at a [rest stop](../exploration/rooms/rest-stops.md). Removing a trauma through rest grants a permenant [stat boost](./character-stats.md#stat-bonuses-and-penalties). *Note: this posses a risk that players will want to grind these buffs. This is mitigated by [encounter generation](./encounter-generation.md) and the deadline, but we will need to be mindful of this.*