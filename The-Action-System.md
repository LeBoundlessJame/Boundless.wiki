# The Action System
Actions are the foundations upon whereby our ancestors did shi or sum fr.

* An action is anything that can be broken down into little timed tasks. 

* Let's say you have an 'attack' action in which the player swings their sword. You may want an animation, a sound effect, and some movement. What the action system really allows us to do is to create a 'timeline' of sorts, in which tasks can be triggered at different times. So, for example, we may want the swing animation to play immediately, but a 5 tick delay before playing a sound effect. To do this, we can use the following code:
```java
public static void swordSwing(PlayerEntity player) {
// 'LinkedHashMap' means that our tasks will be in sequential order, which we want.
// It takes an integer as the first parameter (representing the tick that the task occurs on)
// BiConsumer = Function with 2 inputs (the player and the hero action entity)
LinkedHashMap<Integer, BiConsumer<PlayerEntity, HeroActionEntity> tasks = new LinkedHashMap<>();

// Substitute BoundlessAPI.identifier() with your mod ID as follows: Identifier.of("your_mod_id_here", "animation_name");
AnimationUtils.playAnimation(BoundlessAPI.identifier("sword_swing"), 1.0f); // Sword swing animation
tasks.put(5, (user, heroActionEntity) -> { SoundUtils.playSound(user, SoundEvents.SWEEP) } ); // Sound w/ 5 tick delay

// Add the tasks to a new Action object via builder ( don't forget .build(); at the end!)
Action swordAttack = Action.builder().scheduledTasks(tasks).build();

// Actually perform the action
ActionUtils.performAction(player, swordAttack);
}
```

* And there you go! Creating good abilities can oftentimes mean chaining together different tasks into one coherent action in order to achieve fantastic (say that again) results! Let's take a look at a more complex example:
```java
public static void rangedSlash(PlayerEntity player) {
        if (player.getWorld().isClient) return;

        // Play animation and sound immediately
        AnimationUtils.playAnimation(player, BoundlessAPI.identifier("ranged_slash"), 1.5f);
        SoundUtils.playSound(player, SoundEvents.SWEEP);

        LinkedHashMap<Integer, BiConsumer<PlayerEntity, HeroActionEntity>> tasks = new LinkedHashMap<>();

        // After 5 seconds, shoot an invisible ray from the player's crosshair and see if it hits an entity
        tasks.put(5, (user, heroActionEntity) -> {
            // Works like hitscan in videogames, we specify a user and a range
            EntityHitResult raycastResult = RaycastUtils.raycast(user, 64);

            // 'if the ray finds an enemy and the enemy is a living entity (most mobs), then do something'
            if (raycastResult != null && raycastResult.getEntity() instanceof LivingEntity target) {
                 // Give the user slowness for impact
                 user.addStatusEffect(new StatusEffectInstance(StatusEffects.SLOWNESS, 10, 0, false, false, false)); 
                 // Bypass the enemy's invulnerability frames
                 target.timeUntilRegen = 0;
                 target.damage(target.getDamageSources().generic(), 10);

                 // Knock enemy back
                 target.setVelocity(user.getRotationVector().x * 2f, 0, user.getRotationVector().z * 2f);
                 target.velocityModified = true;

                 SoundUtils.playSound(target, SoundEvents.SLASH_IMPACT);

                 EffekUtils.playEffect(BoundlessAPI.identifier("slash_impact"), target, target.getPos(), 0.4f;
           }
      });

      Action action = Action.builder().scheduledTasks(tasks).build();
      ActionUtils.performAction(player, action);
    } 
```
