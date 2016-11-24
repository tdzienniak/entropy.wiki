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