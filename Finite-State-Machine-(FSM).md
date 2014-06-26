This topic is inspired from [http://en.wikipedia.org/wiki/Finite-state_machine](http://en.wikipedia.org/wiki/Finite-state_machine)

### Practical use of FSM
In software design especially in object oriented programming (OOP), objects have many states and many conditions to change theirs current state to another state. The more of conditions, the higher of complexity level and the harder to represent the design clearly. This is the place where FSM comes in. 

A state diagram can be drawn as a representation of design logic (and is easy to understand), then it wil be an input to implement real code by using an FSM structure. No tranditional complex if-else needed. Easy to develop business logic, easy-to-maintain and easy-to-change in the future.

### Components of an FSM
Generally, an FSM should have these components working together:

1. State - represents current state meaningful name. Possible attributes for a basic state are initial, final, and also can leave blank when it is not first state or last state.
2. Transition - define a relationship between current state and change target state (can even be the current state itself).
3. Action - define what will happen if the transition is triggered. There are two types of action:
 * Entry action - what to do when a transition entering a target state
 * Leave action - what to do when a transition leaving a current state
4. Guard - condition that bind to a transition. The guard value must be true to perform a transition.
5. Event - Something that happens then affects the state transitions. 

### State diagram example
You can start by looking at rich resources [here.](https://www.google.co.th/search?q=state+diagram&espv=2&source=lnms&tbm=isch&sa=X&ei=4MKrU4P4Ms2UuAT4roCYCw&sqi=2&ved=0CAYQ_AUoAQ&biw=1438&bih=673)

Easy to understand example [here.](http://users.csc.calpoly.edu/~jdalbey/SWE/Design/STDexamples.html)
