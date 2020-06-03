As a newbie dev in web front end, I am soon flooded by all the terms. As C++ backgrounded, I feel uncomfortable to start coding without knowing things under the hood, I could, but very very uncomfortable. So this is just some notes for myself to clear my thoughts while reading the related docs.

Before knowing HOW-TO, I'd like to understand why a term (and the related technology) is invented, what unique problem it solves and how. And lastly, what are the alternative ways to solve the problem. In other words, I'd focus on the key concepts, rather than particular implementations.

## React

## [FLUX](https://github.com/facebook/flux)
From [Flux-concepts](https://github.com/facebook/flux/tree/master/examples/flux-concepts):

Flux is an application pattern where data flows in one direction. The main components are:
1. **View** - the UI user sees which reflect the application state
2. **Dispatcher** - the central component which receives actions and send to Store 
3. **Store** - the collection of application's data and state

The data flows with **Action** - either from user does something with UI (UI Action), or from a utility component, e.g., user files are loaded on app start.

![](https://github.com/facebook/flux/blob/master/img/flux-diagram-white-background.png)

The key here are:
1. All Stores will receive Actions dispatched
1. Store can only be mutated on responding to Action
3. Store must emit a **change** after some data/state is changed
4. Action should have a type, and the type should be describe the intention and be implementation agnostic, e.g., single Action of "delete-user" over 3 Actions of "delete-user-id", "clear-user-data", and "refresh-credential"
5. Views must subscribe the **change** event of Store to keep sync with application state

`Q: what are previous patterns? what's the benefit of forcing data to flow in single-direction?`

`Q: how to handle async actions, and resolve conflicts?`

`Q: there are certain actions are view only, e.g., animation, how about those?`

## Redux

## MobX