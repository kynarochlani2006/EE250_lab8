# EE250_lab8

Kyna Rochlani - kynarochlani2006 - rochlani@usc.edu
Ardaan Bhatia - ardaanbhatia7 - ardaanbh@usc.edu

Question 1:

The green distribution corresponds to dimes, which are the smallest and lightest coins in the dataset, weighing approximately 2.268 grams. The blue distribution represents nickels, which have a moderate weight of around 5 grams. The orange distribution corresponds to quarters, which are the heaviest among the three denominations, averaging about 5.67 grams. Even though all coins of a given denomination are designed to have the same weight, minor variations naturally occur due to manufacturing tolerances, material inconsistencies, and wear or surface contamination over time. A vending machine equipped with a weight sensor could measure the coin’s weight and compare it to predefined ranges corresponding to each denomination. For example, if the measured weight falls within the range associated with dimes, the machine would classify it as a dime. Alternatively, a machine-learning classifier trained on labeled data (weight + coin type) could be used.

Question 2:

To measure the reflected amount of light from the coin’s surface, the Grove Light Sensor (Light Dependent Resistor, or LDR) from the Grove Pi Kit can be used. This sensor changes its resistance based on the intensity of light that falls on it, allowing it to detect how much light is reflected by an object. When a coin is placed under a fixed light source, coins with larger surface areas or higher reflectivity will reflect more light, producing higher readings from the sensor. Conversely, smaller or less reflective coins will yield lower readings. By analyzing these reflected light values, the vending-machine system can estimate the coin’s size and surface characteristics, helping it distinguish between different denominations.

Question 3:

Datasets A and D are linearly separable. In these datasets, the two classes (blue and orange) can be divided by a single straight line such that all points of one class fall on one side of the line and all points of the other class fall on the opposite side.
In dataset A, the blue and orange clusters are clearly separated: a straight line (or in higher dimensions, a hyperplane) can cleanly divide them.
In dataset D, the two groups are mostly separated diagonally, and no overlap exists, so a linear boundary would work effectively.

In contrast, datasets B, C, E, and F are not linearly separable.

B and C show overlapping regions where data points of both classes mix together, so no straight line can perfectly separate them.
E has two clusters of each color arranged diagonally opposite each other, meaning multiple linear boundaries would be required.
F is a classic example of non-linear separability, the orange points are surrounded by blue points in a circular pattern, requiring a curved boundary (not a straight line) to separate the classes.

Question 4:

Sometimes, data points cannot be separated by a simple straight line or hyperplane. In such cases, other nonlinear geometric boundaries can be used to separate the classes more effectively. The equations given in the hint represent the following shapes:
a. circle: Useful when one class is surrounded by another (like dataset F).
b. This represents two intersecting lines, which can divide the data into multiple linear regions.
c. This is a parabola, useful when the classes can be separated by a curved, U-shaped boundary.
d. This is an ellipse, which can separate elongated or oval-shaped clusters of data.
e. This represents a hyperbola, suitable for data that lies in opposite quadrants or diagonal clusters.

In summary, when data is not linearly separable, shapes such as circles, ellipses, parabolas, and hyperbolas can be used as nonlinear decision boundaries to separate classes more effectively.

Question 5:

Given the inputs x1 = 2, x2 = 1, x3 = 2, weights w1 = 1, w2 = -2, w3 = 3, and bias b = -2:

z = (1)(2) + (-2)(1) + (3)(2) - 2 = 4

Applying the sigmoid activation function:
y = 1 / (1 + e^(-4)) ≈ 0.98

The approximate output of the neuron is 0.98 (close to 1), meaning the neuron is strongly activated.
