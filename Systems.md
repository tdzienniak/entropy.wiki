Systems are places, where actual funcionality of a game goes. They are used to do things, for example update positions of entities, handling user input etc.

Systems, just like entities and components, have to be registered:

```javascript
game.registerSystem({
  type: 'Movement',
  onCreate() {
    this.movingEntitiesQuery = this.game.createQuery(['Position', 'Velocity']);
  },
  onUpdate(delta) {
    const movingEntities = this.game.getEntities(this.movingEntitiesQuery);

    for (let i = 0; i < movingEntities.length; i++) {
      const entity = movingEntities.entities[i];

      entity.components.postition.x += delta / 1000 * entity.components.velocity.vx;
      entity.components.postition.y += delta / 1000 * entity.components.velocity.vy;
    }
  },
});
```