# Unified Input and Input Bindings

> [#142](https://github.com/marklovers/kaplay/issues/142)

## API

**Defining input bindings in CONFIG**
```js
kaplay({
    // Define buttons
    buttons: {
        up: { keyboard: ["w", "up"], controller: ["dpad-up"] },
    },
    saveButtons: true, // save them in localStorage? (idea)
});
```

**Setting and getting input bindings in runtime**

```js
setButton("up", {
    keyboard: ["w"],
    controller: ["dpad-up"],
});

getButton("up") // get the up bindings 
```

**Using input bindings**

```js
onButtonPress("up") // work as onGamepadButtonPress("dpad-up") and onKeyPress("up")
onButtonDown("up")
onButtonRelease("up")
```