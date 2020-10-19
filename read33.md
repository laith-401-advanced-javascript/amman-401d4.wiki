# Context

Context provides a way to pass data through the component tree without having to pass props down manually at every level.

In a typical React application, data is passed top-down (parent to child) via props, but this can be cumbersome for certain types of props (e.g. locale preference, UI theme) that are required by many components within an application. Context provides a way to share values like these between components without having to explicitly pass a prop through every level of the tree.


# When to Use Context
Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language. For example, in the code below we manually thread through a “theme” prop in order to style the Button component:


ontext API
Context provides a way to pass data through the component tree without having to pass props down manually at every level.

Context provides a way to share values like these between components without having to explicitly pass a prop through every level of the tree.

Context is designed to share data that can be considered “global” for a tree of React components.

Context is primarily used when some data needs to be accessible by many components at different nesting levels.

This inversion of control can make your code cleaner in many cases by reducing the amount of props you need to pass through your application and giving more control to the root components.

# How does it work (Links to an external site.)
You create a context using React.createContext(), which returns a Context object.:
const { Provider, Consumer } = React.createContext()
Then you create a wrapper component that returns a Provider component, and you add as children all the components from which you want to access the context.

Inside a component that’s wrapped in a Provider, you use a Consumer component to make use of the context.
You can also pass functions into a Provider value, and those functions will be used by the Consumer to update the context state.
When using multiple files, you create the content in one file, and import it in all the places you use it.