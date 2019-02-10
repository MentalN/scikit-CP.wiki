The Planet class, defined in the planet.py script, allows the user to simulate the trajectory of a planet around a solar system's sun.


# Numerical Method:

![](Link for the math image)

# Usage Example:

```
# Standard plot
sys = System(500000)
pl1 = Planet(4, 1, -1, 0, 2)
sys.add_planet(pl1)
sys.calc_system(10000, 0.001)
sys.plot()
```

![](Link for the plot sample)
