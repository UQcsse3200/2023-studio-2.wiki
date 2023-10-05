# Overview
Merge Potions and Powerups to reduce Code duplication and accomodate it all in Laboratory

# Usage

## Initialisation:
1. Merging Potion Component, Potion Types and Potion factory into powerups
2. Merging Config Files
2. deleting all unwanted potion files
```java
 public class PowerupConfigs {
    public PowerupConfig healthPowerup = new PowerupConfig();
    public PowerupConfig speedPowerup = new PowerupConfig();
    public PowerupConfig extraLifePowerup = new PowerupConfig();
    public PowerupConfig doubleCrossPowerup = new PowerupConfig();
    public PowerupConfig tempImmunityPowerup = new PowerupConfig();
    public PowerupConfig doubleDamagePowerup = new PowerupConfig();
    public PowerupConfig snapPowerup = new PowerupConfig();
    public PowerupConfig death_potion = new PowerupConfig();
}
```