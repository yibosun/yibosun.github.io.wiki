As a newbie dev in web front end, I am soon flooded by all the terms. As C++ backgrounded, I feel uncomfortable to start coding without knowing things under the hood, I could, but very very uncomfortable. So this is just some notes for myself to clear my thoughts while reading the related docs.

Before knowing HOW-TO, I'd like to understand why a term (and the related technology) is invented, what unique problem it solves and how. And lastly, what are the alternative ways to solve the problem. In other words, I'd focus on the key concepts, rather than particular implementations.

## [FLUX](https://github.com/facebook/flux)

From [Flux-concepts](https://github.com/facebook/flux/tree/master/examples/flux-concepts):

Flux is an application pattern where data flows in one direction. The main components are:
1. **View** - the UI user sees which reflect the application state
2. **Dispatcher** - the central component which receives actions and send to Store 
3. **Store** - the collection of application's data and state

The data flows with **Action** - either from user does something with UI (UI Action), or from a utility component, e.g., user files are loaded on app start.

![](https://github.com/facebook/flux/blob/master/img/flux-diagram-white-background.png)

### Key concepts
1. Single dispatcher
1. All Stores will receive Actions dispatched
1. Store can only be mutated on responding to Action
1. Store must emit a **change** after some data/state is changed
1. Action should have a type, and the type should be describe the intention and be implementation agnostic, e.g., single Action of "delete-user" over 3 Actions of "delete-user-id", "clear-user-data", and "refresh-credential"
1. Views must subscribe the **change** event of Store to keep sync with application state

### Value
Q: what are previous patterns? what's the benefit of forcing data to flow in single-direction?

MVC, which works great for small projects, but is [NOT scalable](https://facebook.github.io/flux/docs/in-depth-overview/) when project grows, as it is easy to introduce cycles, and even infinite loops.
![image](https://user-images.githubusercontent.com/13604352/83606013-c080cf80-a52d-11ea-8aeb-e2c9174fed8c.png)

As comparison, below is the Flux data flow diagram:
![image](https://facebook.github.io/flux/img/overview/flux-simple-f8-diagram-explained-1300w.png)

`Q: what is the definition of small/large projects?`

`Q: how to handle async actions, and resolve conflicts?`

`Q: there are certain actions are view only, e.g., animation, how about those?`

## React
React is solving this - Flux now make sure the data is consistent, how to render the state performantly.

TODO: describe the VirtualDOM and the diff algorithm.

Q: how does that apply to our challenge.

## Redux

## MobX