# (a) Explain the key features of NumPy and highlight the major differences between NumPy arrays and Python Lists with an appropriate examples.

NumPy (Numerical Python) is a powerful Python library used for numerical and scientific computing. It provides support for multi-dimensional arrays, mathematical functions, linear algebra operations, random number generation, etc.

**Key Features of NumPy**
1. N-dimensional Array Object (ndarray)

Core data structure of NumPy.

Supports fast computation compared to Python lists.

**Example**

    import numpy as np

    arr = np.array([1, 2, 3, 4])

    print(arr)

2. Mathematical & Statistical Functions

Fast operations like sum(), mean(), sqrt(), etc.

**Example:**

    np.sum(arr)  # 10
    
    np.mean(arr) # 2.5

3. Vectorized Operations

Performs operations on whole arrays without loops.

**Example:**

    arr * 2   # Output: [2 4 6 8]

4. Efficient Memory Usage

Uses less memory than Python lists.

5. Support for Multi-Dimensional Arrays

**Example:**

    mat = np.array([[1, 2], [3, 4]])
    print(mat)

6. Broadcasting

Allows arithmetic between arrays of different shapes.

**Example:**

    mat + 5  # Adds 5 to every element

7. Integration with Other Libraries

Works efficiently with Pandas, SciPy, Matplotlib, TensorFlow, etc.

***Differences Between NumPy Arrays and Python Lists***

| Feature | NumPy Array | Python List |
|--------|-------------|-------------|
| Speed | Much Faster (C-based implementation) | Slower |
| Memory Usage | Consumes less memory | Uses more memory |
| Data Type | Homogeneous (all elements must be of same type) | Heterogeneous (can store multiple types) |
| Mathematical Operations | Supports vectorized operations (no loops needed) | Requires loops for mathematical operations |
| Multi-Dimensional Support | Built-in support for 1D, 2D, 3D+ arrays | Requires nested lists (less efficient) |
| Functionality | Many built-in mathematical/statistical functions | Limited for numerical operations |

**Example:**

**Numpy Array Example**

    import numpy as np

    arr1 = np.array([1,2,3,4])
    
    arr2 = np.array([5,6,7,8])

    #Element-wise addition
    
    print(arr1 + arr2)
    
    #Output: [6 8 10 12]

**Python List Example**
 
    list1 = [1, 2, 3, 4]
   
    list2 = [5, 6, 7, 8]

    #Adding lists concatenates instead of element-wise addition
  
    print(list1 + list2)
  
    #Output: [1,2,3,4,5,6,7,8]

NumPy performs element-wise mathematical operations, while Python lists do not.

# (b) Develop a Python program using NumPy to create One-dimensional and two-dimensional arrays, and display their shape, dimensions, and data type.

    import numpy as np

    # Creating a One-dimensional NumPy array
    
    one_d_array = np.array([10, 20, 30, 40, 50])

    # Creating a Two-dimensional NumPy array
    
    two_d_array = np.array([[1, 2, 3],
                            [4, 5, 6]])

    # Displaying arrays
    
    print("One-Dimensional Array:")
    
    print(one_d_array)

    print("\nTwo-Dimensional Array:")
    
    print(two_d_array)

    # Displaying shape, dimension, and data type
    
    print("\n--- Array Properties ---")

    print("\n1-D Array Properties:")
    
    print("Shape      :", one_d_array.shape)
    
    print("Dimensions :", one_d_array.ndim)
    
    print("Data Type  :", one_d_array.dtype)

    print("\n2-D Array Properties:")
    
    print("Shape      :", two_d_array.shape)
    
    print("Dimensions :", two_d_array.ndim)
    
    print("Data Type  :", two_d_array.dtype)

**Expected Output**

    One-Dimensional Array:

    [10 20 30 40 50]

    Two-Dimensional Array:

    [[1 2 3]
     
     [4 5 6]]

    --- Array Properties ---

    1-D Array Properties:
  
    Shape      : (5,)
  
    Dimensions : 1
    
    Data Type  : int64

    2-D Array Properties:
    
    Shape      : (2, 3)
    
    Dimensions : 2
    
    Data Type  : int64





