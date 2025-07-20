# The Action System
Actions are the foundations upon whereby our ancestors did shi or sum fr.

* An action is anything that can be broken down into little timed tasks. 

* Let's say you have an 'attack' action in which the player swings their sword. You may want an animation, a sound effect, and some movement. What the action system really allows us to do is to create a 'timeline' of sorts, in which tasks can be triggered at different times. So, for example, we may want the swing animation to play immediately, but a 5 tick delay before playing a sound effect. To do this, we can use the following code:
```java
// We can use a 'method' (or 'function') here for organization.
public static void swordSwing(PlayerEntity player) {
// 'LinkedHashMap' means that our tasks will be in sequential order, which we want.
// It takes an integer as the first parameter (representing the tick that the task occurs on)
// It takes a BiConsumer as the second parameter, which is a function with 2 inputs (the player and the hero action entity being the inputs)
LinkedHashMap<Integer, BiConsumer<PlayerEntity, HeroActionEntity> tasks = new LinkedHashMap<>();
// Here we add a new task with a 5 tick delay which plays a sound.
tasks.put(5, (user, heroActionEntity) -> { SoundUtils.playSound(user, SoundEvents.SWEEP) } );


}
```