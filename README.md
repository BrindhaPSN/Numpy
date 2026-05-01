# NumPy Overview

## Important NumPy functions and properties
- `array.dtype` - shows data type of array elements
- `array.ndim`  - shows number of dimensions
- `array.shape` - shows the shape(rows,columns) of the dataset
- `np.arange()` - to create a quick numerical arrays (start,stop,step,dtype)

## Aggregate Function
- `.mean()` 
- `.median()`
- `.std`
- `.sum()`
- `.min()`
- `.max()`

## Vocab NumPy
- Vector - Single dimensional array
- Matrix - 2 dimensional array
    - `arrayname.T` - to transpose the array - transforming row data into column data
    - `.reshape(rows,cols)` - restructures the existing matrix into new matrix based on given bno of rows and columns
- 3D matrix - 3 dimensional array

# NumPy Module:
### Random module functions
- `random.rand()` - creates random numbers between 0 and 1
- `random.randn()` - generate a single random number
- `random.randn(n)` - generates an array of n random numbers
- `random.randn(m,n)` - generates a 2D array with m rows and n columns
- `random.choice()` - to select random element from array/list
- `random.shuffle()` - shuffle contents of array


# Functions
- `np.maximum()`  - to perform element wise comparison between 2 arrays(can be array or scalar). returns a new array.
- `np.concate()` - to combine 2 or more arrays into one array
- `np.unique()` - to find unique elements from array
- `np.arange()` - creates array for the given range
- `np.argmin()`,`np.argmax()` - returns the index value of min and max element values.
- `np.count_nonzero()` - returns count of non zero elements in an array