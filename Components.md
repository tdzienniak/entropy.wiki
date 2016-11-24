Before you can add component to entity, you have to register it:
```javascript

game.registerComponent({
  type: 'Position',
  onCreate({x, y}) {
    this.x = x;
    this.y = y;
  },
});
```

If only thing you are doing in `onCreate` method is assigning properties from parameter object to properties of component, you can completly ommit `onCreate` method and Entropy will do all the hard work for you:
```javascript
game.registerComponent({
  type: 'Position',
})
```

Then you can add component to entity:
```javascript
// somewhere in enitity's `onCreate` method...

this.add('Position', {
  x: 1,
  y: 1,
});
```