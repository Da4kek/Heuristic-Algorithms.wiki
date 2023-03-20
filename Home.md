# **Heuristic-Algorithms wiki!**

`Here I document whatever I study/read for implementing the algorithms. (contains theoretical and coding concepts of what I implement)`

Term | Description
--- | ---
Evolution | The process by which modern organisms have descended <br> from ancient organisms over time.
Natural Selection | Evolutionary mechanism in which individuals that are better <br> suited to their environment survive <br> and reproduce most successfully
Variation | Difference between traits in individuals of the same species.
Fitness | The ability of an organism to survive and reproduce

## 1. Principal Algorithms
Right now I'm studying EA(Evolutionary Algorithms). I will give brief introductions to the principal classes of EA in current use.
</br>
![Natural Selection](https://cdn.discordapp.com/attachments/915830242692718633/1087409941121335306/image.png)

*how natural selection works*

### 1.1 Genetic Algorithms
> GAs are one of the earliest forms of EA, and remain widely used. Candidate solutions are also known as *chromosomes*.
*Recombination* is typically implemented using the two-point or uniform crossover. Two-point crossover chooses two parent solutions and two crossover points within the solutions. The values of decision variables lying between these two points are then swapped to form two child solutions. Uniform crossover is similar, except that crossover points are created at each decision variable with a given probability.
various forms of selection are used in GAs. *Rank-based* or *tournament selection* are generally preferred.

### 1.2 Evolution Strategies
> Whilst early ESs were restricted to a single search point and used no recombination operator, modern
formulations have converged towards the GA norms, and tend to use both a population of search
points and recombination.
ES is one type of black-box optimization algorithm, born in the family of EA.



[To-be referred](https://lilianweng.github.io/posts/2019-09-05-evolution-strategies/)

### 1.3 Estimation of distribution algorithm
> 

