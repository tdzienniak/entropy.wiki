### 1. Iteration over entities

Object returned from `getEntities` method is __not__ an array. So:
```javascript
const result = game.getEntities(query);

result.lenght !== result.entities.length;
```

Generaly the most performant way to iterate over entites is to use `for` loop:
```javascript
for (let i = 0; i < result.length; i++) {
  const entity = result.entities[i];

  // do something with `entity`
}
```

If you know, that the query result will always contain small number of entitities, you can use `forEach` method, which is less performant, but looks cleaner:
```javascript
result.forEach(entity => {
  // do something with `entity`
});
```

### 2. Modifications of entities and engine state

Modifications of entities (adding/removing components) and modifications of engine (adding/removing entities, adding/removing systems) are usually not immediate. They happen at the end of each frame, __after all systems have run__.

However, if game loop is not running, changes are immediate. In case of entities, components modifications are immediate if and only if entity is not added to the engine or is in adding queue.

__Example:__ we have two systems, `System1` and `System2`. `System2` updates after `System1` and they both operate on the same set of entities. When entities are modified in `System1`, `System2` will not see this changes in the same frame, but in the next.