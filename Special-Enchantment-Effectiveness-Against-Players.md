Gamerule ID: `specialEnchantAgainstPlayersPercentEffectiveness`  
Default Value: `0.4`  
Data Type: Double

This gamerule modifies how much damage any special damage enchantment can do against players. It does not affect Sharpness, but will affect Smite, Rebel, or any other special damage enchantment.  
The final damage that is added by the enchantment is multiplied by the gamerule value.

Put simply:
```javascript
damage_against_mobs = weapon_damage + enchantment_damage;
damage_against_players = weapon_damage + (enchantment_damage * specialEnchantAgainstPlayersPercentEffectiveness.value);
```

## Note
* The lower limit on this gamerule is `0.0`, which would nullify the enchantments against players.
* There is no upper limit on the gamerule, you could - for some reason - choose to multiply damage by 100.
* If you want the enchantments to be equivalent to Sharpness, then set the value to `0.25`.