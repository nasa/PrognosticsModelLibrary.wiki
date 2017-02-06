Class for defining a model for prognostics

## Description
The PrognosticsModel class is a wrapper around a mathematical model of a system as represented by a state, output, input, and threshold equations. It is a subclass of the Model class, with the addition of a threshold equation, which defines when some condition, such as end-of-life, has been reached.

## Methods:
- thresholdEqn - equation evaluating whether some region of the state space has been reached.
- simulateToThreshold - function to simulate the model up to the point where there threshold evaulates to true

See also [[Model]].