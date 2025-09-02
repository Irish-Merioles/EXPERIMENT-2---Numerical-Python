#  Programming Assignments𓂃˖˳·˖ ִֶָ ⋆☄️⋆ ִֶָ˖·˳˖𓂃 ִֶָ 
This repository contains my programming assignment for **ECE 2112: Advanced Computer Programming and Algorithms**.

## ✧˖°. Contents

### ✨ [Experiment 2 – Numerical Python](Experiment2.ipynb) 
── .✦ codes and functions incorporated in the NumPy library.
 
### Normalization Problem
Normalization is a basic preprocessing technique in data analytics. It involves centering (subtracting the mean) and scaling (dividing by the standard deviation).

Steps:

1. Create a random 5 × 5 ndarray and store it as X.
2. Compute the mean and standard deviation using .mean() and .std().
3. Apply normalization.
4. Save the normalized ndarray as X_normalized.npy.
	​
```python
import numpy as np

# Create a random 5x5 ndarray
X = np.random.rand(5, 5)

# Compute mean and standard deviation
mean = X.mean()
std = X.std()

# Normalize
X_normalized = (X - mean) / std

# Save result
np.save("X_normalized.npy", X_normalized)

print("Original X:\n", X)
print("\nNormalized X:\n", X_normalized)
 
 ```
 ### Divisible by 3 Problem
Create a 10 × 10 ndarray that contains the squares of the first 100 positive integers.

Steps:

1. Generate the first 100 positive integers using np.arange(1, 101).
2. Square them using exponentiation.
3. Reshape into a 10 × 10 ndarray.
4. Filter elements divisible by 3 using modulo operator %.
5. Save 
	​
```python
# Create a 10x10 ndarray of squares of first 100 integers
A = np.arange(1, 101) ** 2
A = A.reshape(10, 10)

# Find elements divisible by 3
div_by_3 = A[A % 3 == 0]

# Save result
np.save("div_by_3.npy", div_by_3)

print("10x10 Array of Squares:\n", A)
print("\nElements divisible by 3:\n", div_by_3)

 ```

#### Output Files

[X_normalized.npy](X_normalized.npy)  → contains the normalized 5×5 array.

[div_by_3.npy](div_by_3.npy) → contains the extracted elements divisible by 3.
