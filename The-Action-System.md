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

AnimationUtils.playAnimation(BoundlessAPI.identifier("sword_swing"), 1.0f); // Sword swing animation
tasks.put(5, (user, heroActionEntity) -> { SoundUtils.playSound(user, SoundEvents.SWEEP) } ); // Sound w/ 5 tick delay

// Add the tasks to a new Action object via builder ( don't forget .build(); at the end!)
Action swordAttack = Action.builder().scheduledTasks(tasks).build();

// Actually perform the action
ActionUtils.performAction(player, swordAttack);
}
```

* And there you go! Creating good abilities can oftentimes mean chaining together different tasks into one coherent action in order to achieve fantastic results!