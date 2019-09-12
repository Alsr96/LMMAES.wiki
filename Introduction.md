# Introduction to ES
Evolutionary strategies (ES) are zero order optimisation algorithms. They consist of a mutation and selection operators which create new solutions, the better solutions are selected and these steps are repeated till the stop condition is met. There are different types of mutation operation, a common method is to mutate using normal distribution. The simplest algorithm is to mutate the parent, check if the generated solution is better, if it is better then make it the parent of the next iteration. Mutation can also generate many solutions which have to be evaluated, the best solution can be selected or the best few can be recombined in some way to generate the next solution. Recombination can be a weighted average based on rank or fitness function of the best few solutions.

## CMAES
Co-variance Matrix Adaption Evolutionary Strategy (CMAES) is the most popular type of evolutionary strategy. A number of samples are selected from a modified normal distribution (mutation operation) centred around the best current solution with a given step size which indicates the strength of mutation. These solutions are evaluated and the best few are selected and recombined to form the parent of the next iteration. The normal distribution is modified using a co-variance matrix (specifically the square root of the co-variance matrix), the co-variance matrix approximates (improved over iterations) a hessian matrix which represents the local topology. Therefore it has O(n<sup>2</sup>) storage and O(n<sup>2</sup>) time cost, this is not a problem for lower dimensions but quickly becomes slow for higher dimensions.

## MAES


## LMMAES

