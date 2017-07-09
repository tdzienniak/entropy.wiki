Entities are like game objects, but not exactly. In most game engines game object implements some functionality, for example `update` method, that describes what to do with game objects of some type. Entities don't do anything, they are just bags of components. Only thing you can do with entity is to add or remove components. Let's stick to our bouncing balls game example. The most important entity will be of course Ball entity:

```javascript
game.registerEntity({
  type: 'Ball',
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

Now, we can add entity to our game:

```javascript
game.addEntity('Ball', {
  x: 1,
  y: 1,
  vx: 10,
  vy: 0,
  radius: 5,
  texture: 'ballTexture.png',
});
```
