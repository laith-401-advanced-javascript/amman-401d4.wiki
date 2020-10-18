# Add Item 


Five Important Rules for Hooks
Before we create our own Hook, let's review a few of the major rules we must always follow.

Never call Hooks from inside a loop, condition or nested function
Hooks should sit at the top-level of your component
Only call Hooks from React functional components
Never call a Hook from a regular function
Hooks can call other Hooks

![](https://d585tldpucybw.cloudfront.net/sfimages/default-source/default-album/reactstatehook-04n054a108f6e739248898fad28d2ed3da9c6.gif?sfvrsn=137e3710_1)

Custom Hooks
What are custom hooks?

Extract duplicated logic from components

Share common functionality

But not State
Takes advantage of useEffect lifecycle

Common use cases - make things DRY

Handle forms easily

Pre-fetch API data

Connect to services (like socket.io, Q, etc.)