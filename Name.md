The name component assigns a name to an object which can be used to search on, or to assign animations to.

```ts
leftLeg.add([
  sprite(),
  name("left-foot")
])

character.get({name: "left-foot"})
```