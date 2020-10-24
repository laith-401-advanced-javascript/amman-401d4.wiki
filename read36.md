#  redux 

![](https://cdn-media-1.freecodecamp.org/images/1*LGGCJPkm_P-dpjlTKlFymw.gif) 

* Redux is a predictable state container for JavaScript apps.
 
* Redux takes away some of the hassles faced with state management in large applications. It provides you with a great developer experience, and makes sure that the testability of your app isn’t sacrificed for any of those.

## Three principles 

1- Have a single source of truth: The state of your whole application is stored in an object tree within a single Redux store.
 
In simple terms, with Redux, it is is advisable to store your application state in a single object managed by the Redux store. It’s like having one vaultas opposed to littering money everywhere along the bank hall.


![](https://cdn-media-1.freecodecamp.org/images/1*aG_sU6CyVDRW9iy4SfuKRg.png) 

2. State is read-only:

The only way to change the state is to emit an action, an object describing what happened.

One that looks like this:

```
{ 
  type: "WITHDRAW_MONEY",
  amount: "$10,000"
}

```

In the context of a Redux application, this object is called an action! It always has a type field that describes the action you want to perform. In this case, it is WITHDRAW_MONEY.

3- changes are made with pure function  : the pure function is 

To specify how the state tree is transformed by actions, you write pure reducers.
As we proceed, I’ll explain what a “pure” reducer means. For now, what’s important is to understand that, to update the state of your application (like you do with setState in React,) your actions must always be sent off (dispatched) to the reducers to get your new state.


