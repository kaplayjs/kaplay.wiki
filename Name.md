**Work on this component is finished**

The named component assigns a name to an object which can be used to search on, or to assign animations to.

```ts
leftLeg.add([
  sprite(),
  named("left-foot")
])

character.query({name: "left-foot"})
```