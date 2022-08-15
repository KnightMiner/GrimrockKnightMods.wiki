# Toorum

The Toorum module is designed to allow a single member party challenge run similar to the secret Toorum mode in Grimrock 1.

## Usage

To use the Toorum module, create a party with only one member and start the game. Note anything you change about the champion will be reflected when you start the game, so it is encouraged to fully configure the character.

### Start Game

Once you start the game, the champion receives +1 skill point (for a total of 3 skill points, or 4 with the skilled trait). You can apply this skill point to any skill you wish. The party also has "Toorum mode" enabled, granting you double movement speed.

In addition, the champion automatically receives several traits (some hidden) to give the champion a better chance. All of these traits can be disabled using `config.lua`.
* **Toorum stats**: grants +3 strength, +3 dexterity, +3 vitality, and +2 willpower. This makes up the difference for the extra starting stats Toorum had in Grimrock 1
* **Thunderstruck**: doubles attack speed.
* **Perspicacious**: grants +1 skill point every other level
* **Unresurrectable**: allows the champion to use potions of resurrection when alive. Resurrection potions will clear most status effects (including many positive ones) and fully restore both health and energy
* **Death Cheat**: If you die while there is a crystal shard in your inventory, the crystal will automatically be used to revive you, preventing a game over.
* **Medusa Curse**: Changes medusa from inflicting petrify (instant kill with 1 party member) to inflicting curse (no EXP gain) and slow (half attack speed). Both status effects can be removed using a resurrection potion (with unresurrectable) or using a healing crystal.

In addition, there are some traits that are disabled by default that may be enabled:

* **Skill Crystals**: Gain +1 skill point when using a healing crystal. Currently only works with single use healing crystals, but will eventually be changed to work once per crystal.

### Classic Toorum

![image](https://user-images.githubusercontent.com/12155288/184577702-7fde05aa-3fa6-45eb-a3c6-249220df5a6d.png)

If you want a "classic Toorum", use the following settings (as seen in the screenshot above):
* **Name**: Toorum
* **Race**: Human
* **Class**: Fighter
* +5 Strength
* +2 Dexterity
* +3 Vitality
* **Traits**: Skilled, Tough
* **Skills**: Heavy Weapons, Armor, Earth Magic

Once you start the game, apply the extra skill point to armor to gain light armor proficiency.
