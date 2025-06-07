We want to avoid superfluous recalculation of world areas:
* Fixed tiles' world areas never change.
* Only when objects move, rotate or scale does their world area change.
* When a level moves, all tiles, even fixed ones, need their world area recalculated.

Basically, an area needs it's world area updated if:
* The shape, area offset or scale changes.
* The transform of the object changes.
* The transform of an ancestor changes.

