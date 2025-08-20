Animate works, but its API right now is confusing for new users:

* Animate keeps it's own timeline, which is updated automatically. While convenient, people don't know they need to reset this timeline when they want to play the constructed animation.
* Animate saves a hierarchical animation, but synced play is not provided.

# Component methods

## animation.get(name: string)

Returns the specified animation in order to define it.

```ts
const anim = obj.animation.get("idle");
anim.animate("opacity", [1.0, 0.0, 1.0]); // Overwrites if this track already exists
```

## animation.play(name?: string, opt?: PlayOpt)

To make it easier for users, and more practical, animations will be named. So obj.animation.play("walk") and obj.animation.play("idle") will reset the timeline and play the specified animations.
Omitting the name will play the default animation.
PlayOpt will contain options such as blending parameters to blend between animations.

```ts
obj.animation.play("idle");
```

## animation.stop(name?: string)

Stops the animation if any.

```ts
obj.animation.stop();
```

# Animation methods

## animate(name: string, values: T[], opt? AnimateOpt)

Applies animation to a property.

```ts
const anim = obj.animation.get("idle");
anim.animate("opacity", [1.0, 0.0, 1.0]); // Overwrites if this track already exists
anim.animate("pos", [vec2(0,0), vec2(0,-2), vec2(0,0)]);
```

Applies animation to a descendant's property.

```ts
const anim = obj.animation.get("idle");
anim.animate("/upper-arm/lower/arm/hand/angle", [0.0, 45.0, 0.0]);
```

# Animating the sprite component

The sprite component could be animated by just animating the frameIndex. Right now animation code (like loops, ping-pong etc) is duplicated. Sprite could use animate to do this instead. This would make sprite more lightweight since a non-animated sprite would not need to bother with animation or update() at all. Nothing API-wise would change for existing users. If the sprite definition has animation, it would add an animate component and load the animation into the keyframes of the frameIndex channel.

Additionally, the play() method would work for both animate and sprite, since it would be part of animate only and sprite animations can be augmented by other animated properties. An enemy can fade out during the hit sprite animation, a chest can shake while the sprite animation for opening it plays.

```ts
const chest = add([
  pos(p),
  sprite("chest")
]);
// The open animation was added automatically from the sprite animations in chest
const open = chest.getAnim("open");
// A relative shake animation is added to the position
open.animate("pos", shake, { relative: true });
// Plays the chest opening sprite animation and shakes it
chest.play("open");
```