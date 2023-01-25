* Use the [[Data Inspector|https://www.foundryvtt-hub.com/package/data-inspector/]] module to add a new "Data" button to the header of Foundry actor sheets; this will bring up a listing of all attributes & flags being stored on that character.
* I don't recommend modifying most of these via [Monk's Active Tile Triggers]. If you need a tile to modify one of them, use [[DFred's Convenient Effects|https://foundryvtt.com/packages/dfreds-convenient-effects|]]  to modify the attribute, then use a tile to toggle the [[Convenient Effect|MATT-Convenient Effect]].
* 

# D&D 5th Edition

## Ability Scores

Start with `abilities.`

Then pick your attribute.
* `str.`
* `dex.`
* `con.`
* `int.`
* `wis.`
* `con.` 

Then pick your type.

* `value` = Intelligence score
* `mod` = Intelligence bonus
* `save` = Intelligence saving throw.

So checking for a character's strength score would be `abilities.str.value`.

## Skills

Passive Perception is `skills.prc.passive`, **NOT** `skills.per.passive`.

## Currency

| Coins | Description | Values | Notes |
| ------------- | ------------- | ------------- | ------------- |
| currency.pp | Coinage, platinum |  Integer  | |
| currency.gp | Coinage, gold |  Integer  | |
| currency.ep | Coinage, electrum |  Integer  | |
| currency.sp | Coinage, silver |  Integer  | |
| currency.cp | Coinage, copper |  Integer  | |