Entities are like game objects, but not exactly. In most game engines game object implements some funcionality, for example `update` method, that describes what to do with game objects of some type. Entities don't do anything, they are just bags of components. Only thing you can do with entity is to add or remove components. Let's stick to our bouncing balls game example. The most important entity will be of course Ball entity:

```javascript
game.registerEntity({
  onCreate({ x, y, vx, vy, radius, texture }) {
    // `add` method calls can be chained
    this
      .add('Position', { x, y })
      .add('Velocity', { vx, vy })
      .add('Radius', radius)
      .add('Sprite', texture)
  }
});
```

_Note: all these components should be registered earlier_

