To extend possibilities of Entropy, you can write plugins. Plugin is a factory function, that takes one argument. This argument is an object, that has two properties:
- `game` - game instance
- `config` - object with config passed during creation of game instance

It also has to have static property `prop`. This property name will be used to attach plugin instance to game instance and to get config values.

It will become clear, when you see the code:
```javascript
// plugin definition
const MyPlugin = (opts) => {
  const instance = Object.create({
    myPluginMethod() {
      return 'bar';
    }
  });

  instance.myVar = opts.config.someConfigVar;

  return instance;
}

MyPlugin.prop = 'myPlugin';

// plugin must be registered before game instance is created
Entropy.registerPlugin(MyPlugin);

const game = Entropy({
  myPlugin: {
    someConfigVar: 'foo',
  },
});

// at this point our plugin was initialized and we can use it
game.myPlugin.myVar; // foo
game.myPlugin.myPluginMethod(); // bar
```

