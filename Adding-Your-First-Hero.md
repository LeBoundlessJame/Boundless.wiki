To add your first hero, simply create your own hero class like so:
```java
public class RobotHero extends Hero {
    public RobotHero() {
        // Example 'loadout', which binds the dodge ability to ability key 2 (F by default)
        AbilityLoadout loadout = AbilityLoadout.builder().ability("key.boundless.ability_two", MeleeCombatAbilities.DODGE).build();
        ABILITY_LOADOUTS.put("LOADOUT_1", loadout);
           
        // Create hero data, specifying the hero name, the display name, and the default hero loadout.
        this.heroData = HeroData
                .builder()
                .name("robot_hero")
                .displayName("Robot Hero")
                .defaultAbilityLoadout(ABILITY_LOADOUTS.get("LOADOUT_1"))
                .build();

        // Finally, register the hero!
        this.registerHero();
    }
}
```

After this, we create our own Hero Registry. All heroes can be stored in this class.

```java
public class HeroRegistry {
    public static RobotHero ROBOT_HERO = new RobotHero();
    public static void initialize() {}
}
```

Finally, reference the initialize method in your mod initializer / main mod class. This makes our registry known to the game so that the heroes can actually be registered! **This step ONLY needs to be done once.** Once you have initialized it, it is known to the game!

```java
public class BoundlessHeroes implements ModInitializer {
	@Override
	public void onInitialize() {
		HeroRegistry.initialize();
		LOGGER.info("Boundless Heroes Initialized!");
	}
}
```
