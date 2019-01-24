The Oscillator class, contained in the script oscillator.py, allows the user to create an oscillator an object with specific parameters simulate it's oscillatory motion.

# Numerical Method

The Euler-Cromer numerical method is used for solving the oscillator.

![](https://raw.githubusercontent.com/MentalN/scikit-CP/master/wiki/classicalMech/pic.jpg)

# Usage Example

This example might be familiar as it is the same plot with the same parameters used in the project's logo:


`# Standard plot`
`m = Oscillator(i_length=9.8, i_ang=0.2, i_o=0, i_damp=0.5, ohm_d=0.66, f_d=1.2)`
`m.oscillate(1000, 0.04)`
`m.plot()`

![](https://github.com/MentalN/scikit-CP/blob/master/wiki/classicalMech/plot.jpg)


`# poincare plot`
`m = Oscillator(i_length=9.8, i_ang=0.2, i_o=0, i_damp=0.5, ohm_d=0.66, f_d=1.2)`
`m.oscillate(1000, 0.04)`
`m.poincare_plot()`

![](https://github.com/MentalN/scikit-CP/blob/master/wiki/classicalMech/poincare.jpg)