This topic is inspired from [http://en.wikipedia.org/wiki/Finite-state_machine](http://en.wikipedia.org/wiki/Finite-state_machine)

### Practical use of FSM
In software design especially in object oriented programming (OOP), objects have many states and many conditions to change theirs current state to another state. The more of conditions, the higher of complexity level and the harder to represent the design clearly. This is the place where FSM comes in. 

A state diagram can be drawn as a design logic (and is easy to understand) and then implement by using an FSM. No tranditional complex if-else needed.

### Components of an FSM
Generally, FSM should have these components:
1. State - represents current state meaningful name
2. Transition - define relationship between current state and change target state.