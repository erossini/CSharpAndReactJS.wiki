React.createClass
===
The createClass method will create a new component class in React. createClass
can be created with an object, which must have a render() function. The basic
implementation of createClass is as follows, where specification is the object that will
contain the render() method.

`React.createClass( specification );`

React.Children.map
===
React.Children.map is a function within React.Children. It’s an object that holds
several helper functions that allow you to easily work with your components properties
_this.props.children_, which will perform a function on each of the immediate children
contained and will return an object. The usage for React.Children.map is as follows

`React.Children.map( children, myFn [, context])`

Here, the children argument is an object containing the children you want to target.
The function, myFn, is then applied to each of the children. The final argument, context,
is optional and will set this on the mapping function.

React.Children.forEach
===
forEach is another utility that can be used on _this.props.children_ in React. It is similar
to the _React.Children.map_ function except that it does not return an object.

`React.Children.forEach( children, myFn [, context])`

React.Children.count
===
The count method will return the number of components that are contained in
this.props.children. The function is executed as follows and accepts a single argument,
an object.

`React.Children.count( children );`

React.Children.only
===
The only method will return the only child that is in this.props.children. It accepts
children as a single object argument, just as the count function.

`React.Children.only( children );`

React.createElement
===
The createElement method will generate a new ReactElement. It is created using at least
one, and optionally up to three, arguments to the function—a string type, optionally an
object props, and optionally children. 

`React.createElement( type, [props[, [children ...] );`

React.cloneElement
===
This method will clone a ReactElement based on a target base element provided as
a parameter. Optionally, you can accept a second and third argument—props and
children. 

`React.cloneElement( element, [props], [children ...] );`

React.DOM
===
This object provides utility functions that help to create DOM elements if you are not
utilizing JSX. Instead of just writing `<div>my div</div>` in JSX, you could create the
element by writing something like the following.

`React.DOM.div(null, "my div");`

React.createFactory
===
React.createFactory is a function that will call createElement on a given ReactElement
type. 

`React.createFactory( type );`

React.render
===
React.render will take a _ReactElement_ and render it to the DOM and it's required for each React component. React only knows where to place the element by you providing it with a container, which is a DOM
element. Optionally, you can provide a callback function that is executed once the
ReactElement has been rendered to the DOM node.

`React.render( element, container [, callback ] );`

React.renderToString
===
React.renderToString is a function that will allow you to render a ReactElement to its
initial HTML markup. As you might assume, this is not as useful in the web browser as
it would be on a server-side rendered version of your React application. This feature is
used to serve your application from the server. In fact, if you call React.render() on an
element that has been rendered with React.renderToString on the server, React is smart
enough to only need to attach event handlers to that element and not remanipulate the
entire DOM structure.

`React.renderToString( reactElement );`

React.findDOMNode
===
React.findDOMNode is a function that will return the DOM element of the supplied React
component or element that is passed into the function:

`React.findDOMNode( component );`

