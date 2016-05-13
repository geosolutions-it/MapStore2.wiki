MapStore2 fully embraces both ReactJS and Redux concepts, enhancing them with the **plugin** concept.

A plugin in MapStore2 is a smart ReactJS component that is:
 * **connected** to a Redux store, so that some properties are automatically wired to the standard MapStore2 state
 * **wired** to standard actions for common events

In addition a plugin: 
 * declares one or more **reducers** that need to be added to the Redux store
 * is fully **configurable** to be easily customized to a certain level

## Building an application using plugins
TODO

## Developing a plugin
An example is better than a thousand words:

```javascript

// this is a dumb component
const MyComponent = require('../components/MyComponent');

// let's wire it to state and actions
const MyPlugin = connect((state) => ({
   myproperty: state.myreducer.property
}), {
   myaction
})(MyComponent);

// let's export the plugin and a set of required reducers
const myreducer = require('../reducers/myreducer');
module.exports = {
   MyPlugin,
   reducers: {myreducer}
};
```
