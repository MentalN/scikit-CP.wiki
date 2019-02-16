The class Walker, contained in the script walker.py, allows the user to simulate a random walker, which can self-avoid, in 2D or 3D.




# Usage Example - 2D:

```
# Example of 2d random walker
jon = Walker()
jon.walk_2d(100)
jon.plot()
```
![](https://github.com/MentalN/scikit-CP/blob/master/wiki/RandomSystems/walker/walker2d.jpg)



```
kanye = Walker()
kanye.saw_2d(100)
kanye.plot()

```
![](https://github.com/MentalN/scikit-CP/blob/master/wiki/RandomSystems/walker/saw2d.jpg)






# Usage Example - 3D:


```
sierra = Walker()
sierra.walk_3d(100)
sierra.plot()
```
![](https://github.com/MentalN/scikit-CP/blob/master/wiki/RandomSystems/walker/walker3d.jpg)



```
emma = Walker()
emma.saw_3d(100, False)
emma.plot()
```
![](https://github.com/MentalN/scikit-CP/blob/master/wiki/RandomSystems/walker/saw3d.jpg)