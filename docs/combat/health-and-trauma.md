## Health Bars

The player has 3 health bars. When one health bar is depleted (by damage taken from enemies), time slows and they receive a trauma (choice from 3). Damage from one health bar does not transfer over to another, so a powerful attack can do at most 1 health bar of damage. If all 3 health bars are depleted, player dies and respawns at the last [rest stop](../exploration/rooms/rest-stops.md). 

Resting at a [rest stop](../exploration/rooms/rest-stops.md) refills all health bars.

### Health / Damage Scale

Incoming damage is relatively high i.e. 2-4 hits will deplete a health bar. If base health is 100 per bar, basic enemy attacks should deal ~30 damage

### Fall Damage

The player does not take any damage from falling from high places, but does lose a health bar from falling into [dark pits](../exploration/dynamic-features.md#dark-pits).

## Trauma

Each trauma is a temporary [stat penalty](./character-stats.md#stat-bonuses-and-penalties) that lasts until the player dies, or rests at a [rest stop](../exploration/rooms/rest-stops.md). Removing a trauma through rest grants a permenant [stat boost](./character-stats.md#stat-bonuses-and-penalties). *Note: this posses a risk that players will want to grind these buffs. This is mitigated by [encounter generation](./encounter-generation.md) and the deadline, but we will need to be mindful of this.*