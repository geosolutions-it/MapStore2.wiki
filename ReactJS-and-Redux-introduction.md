# ReactJS
ReactJS 0.13.x is used to develop MapStore2. The main purpose of ReactJS is to allow writing the **View** of the application, through the composition of _small components_, in a _declarative way_.

Components are written using a "templating" language, called **JSX**, that is a sort of composition of HTML and Javascript code. The difference between JSX and older approaches like _JSP_ is that JSX templates are mixed with Javascript code inside javascript files.

## ReactJS component example
Component definition:

```javascript
var MyComponent = React.createClass({
   render: function() {
       return <h1>{this.props.title}</h1>;
   }
});
```

Component usage:
```javascript
React.render(<MyComponent title="My title"/>, document.body);
```
## Properties, State and Event handlers
Components can define and use **properties**, like the title one used in the example. These are immutable, and cannot be changed by component's code.

Components can also use **state** that can change. When the state changes, the component is updated (re-rendered) automatically.

```javascript
var MyComponent = React.createClass({
   getInitialState: function() {
      return {
         title: 'CHANGE_ME'
      };
   },
   changeTitle: function() {
      this.setState({
         title: 'CHANGED'
      });
   },
   render: function() {
       return <h1 onClick={this.changeTitle}>{this.state.title}</h1>;
   }
});
```
In this example, the initial state includes a title property whose value is CHANGE_ME.

When the h1 element is clicked, the state is changed so that title becomes CHANGED.

The HTML page is automatically updated by ReactJS, each time the state changes (each time this.setState is called). For this reason we say that JSX allows to declaratively describe the View for each possible application state.

## Lifecycle hooks
Components can re-define some lifecycle methods, to execute actions in certain moments of the component life.

```javascript
var MyComponent = React.createClass({
   ...
   componentWillMount: function() {
       console.log('not mounted yet');
   },
   componentDidMount: function() {
       var domElement = React.findDOMNode(this);
       console.log('DOM mounted');
   },
   ...
});
```

#Redux
