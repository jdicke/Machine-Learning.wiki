Reducing loss helps the module become more accurate.

Approaches:

1. Iterative process - Starts with a wild guess and then adjusts weights to see which one has the smallest loss.
    * Good with scaling data
    * Computing loss can have different loss functions...an example is the squared loss function.

2. Gradient descent - Calculates the derivative of the slope of the curve and takes a step in the negative gradient to reduce loss.

3. Learning Rate - Used in gradient descent. In gradient descent the learning rate is multiplied by this to adjust how fast a system will learn. (Step size)
    * Hyper-parameters determine how fast the system will learn and lots of time is spent here to have the most efficient system.

4. Stochastic Gradient Descent - Chooses items at random in our data calculates a big average from one iteration.
    * A batch is the total number of examples used in the gradient in one run.
    * Can be very noisy
    * Stochastic means that one example is chosen at random
