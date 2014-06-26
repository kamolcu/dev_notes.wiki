This topic is inspired from [http://en.wikipedia.org/wiki/Finite-state_machine](http://en.wikipedia.org/wiki/Finite-state_machine)

### Practical use of FSM
In software design especially in object oriented programming (OOP), objects have many states and many conditions to change theirs current state to another state. The more of conditions, the higher of complexity level and the harder to represent the design clearly. This is the place where FSM comes in. 

A state diagram can be drawn as a design logic (and is easy to understand) and then implement by using an FSM. No tranditional complex if-else needed.

### Components of an FSM
Generally, FSM should have these components:

1. State - represents current state meaningful name.
2. Transition - define a relationship between current state and change target state (can even be the current state itself), also in which condition to trigger the transition.
3. Action - define what will happen if the transition is triggered. There are two types of action:
 * Entry action - what to do when a transition entering a target state
 * Leave action - what to do when a transition leaving a current state
4. Guard - condition that bind to a transition. The guard value must be true to perform a transition.



