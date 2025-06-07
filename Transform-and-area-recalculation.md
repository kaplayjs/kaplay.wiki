We want to avoid superfluous recalculation of world areas:
* Fixed tiles' world areas never change.
* Only when objects move, rotate or scale does their world area change.
* When a level moves, all tiles, even fixed ones, need their world area recalculated.

Basically, an area needs it's world area updated if:
* The shape, area offset or scale changes.
* The transform of the object changes.
* The transform of an ancestor changes.

There are several ways to implement this, but all come with pros and cons:
* Always recalculate.
* Recalculate in fixed points in the pipeline, allow the user to update manually.
* Use dirty flags.

# Always recalculate

This is how it works now, worldArea() just transforms the local area using the transform.

## Pros

* The world area is always up-to-date.

## Cons

* If the world area didn't change, we do unnecessary calculations.

# Recalculate during pipeline

We recalculate between update and draw. This way draw has the newest world area when clipping. If the area participates in the physics step(s), it is updated when moved during physics. So update also gets the updated world area.
For the edge case where someone changes something in update and expects to retrieve the updated word area, a custom refresh flag can be passed to worldArea().

## Pros

* The world area is always up-to-date for most uses.
* When doing out of the ordinary things, the user can force recalculation.

## Cons

* ??

# Dirty flags

