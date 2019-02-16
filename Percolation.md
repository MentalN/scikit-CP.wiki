The class Fluid, contained in the script percolation.py, allows the user to simulate percolation recursively, and highlight particles without neighbors.

# Usage Example:

Size of the lattice: 100

Probability of particle at point x,y = 0.4

```
# Example use case
example = Fluid(100, 0.4)
example.percolate()
example.detect_clusters()
example.plot()
```

![](https://github.com/MentalN/scikit-CP/blob/master/wiki/RandomSystems/percolation/percolation.jpg)
