# Tensors
## What are Tensors ?
Tensors are basically a container that stores number, it just a kind of Data Structure(The way of stroing data)
Vectors and matrices are basically a tensor 
0 Dimensions -> scalar(Single No.)
List of Numbers -> Vectors
2D Numbers -> Matrix 
Scientists developed a general term for 0D, 2D, 3D and so on as Tensor 
PTR-> ndimensional array and tensors are same 

- OD tensor : 
import numpy as np
a = np.array(4)
a.ndim -> 0

- 1D tensor/vector :
arr = np.array([1,2,3,4])
arr.ndim -> 1
PTR -> It is a 1D tensor but inside if someone ask about vector then it called 4D vector

- 2D tensor/Matrices : 
When we create multiple vectors then it is called
mat = np.array([1,,2,3],,[4,5,,6,],[7,8,9])
mat.ndim -> 2

### Rank and Axes
Number of dimensions = Rank = Axis 

### Shape 
How many rows and columns are there in a matrix, let's say (2,3) and (3,2)

### Size of a tensor 
Multiply the shape and you will get the shape let's say (2,3) -> 2*3 -> 6
but this is not true for scalar case, for scalar it always 1  