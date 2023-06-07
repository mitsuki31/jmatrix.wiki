# <a name="what-matrix"></a> **What is Matrix?**

In [mathematics](https://en.wikipedia.org/wiki/Mathematics), a matrix is a [rectangular](https://en.wikipedia.org/wiki/Rectangle) [array](https://en.wikipedia.org/wiki/Array_variable) or table of numbers, arranged in rows and columns, and enclosed by brackets `( )` or square brackets `[ ]`, which is used to represent a [mathematical object](https://en.wikipedia.org/wiki/Mathematical_object) or a property of such an object. Numbers arranged in a matrix are called matrix **elements** or **entries**.  
Matrices are usually symbolized using upper-case letters, while the corresponding lower-case letters, with two subscript indices. Matrices are widely used in various fields, including mathematics, computer science, physics, and engineering, to represent and manipulate data.  
> `A` is to represent the matrix itself.  
> <code>a<sub>11</sub></code> or <code>a<sub>1,1</sub></code> to represent the entries.

## <a name="matrix-row"></a> **Row Matrix**  

**Row matrix** is arrangement of numbers (*elements*) that are arranged in a horizontally manner. A row matrix has only one row with multiple [columns](#matrix-column). The row matrix order is `1 x n`, and has `n` [columns](#matrix-column).  

**Example:**
```
[1] → Row 1
[2] → Row 2
[3] → Row 3
[4] → Row 4     Total rows = 4
```

```
[1, ... n] → Row 1
[2, ... n] → Row 2
[3, ... n] → Row 3
[m, ... n] → Row m
```

### <a name="prop-row-matrix"></a> Properties of Row Matrix

- A row matrix has numerous [columns](#matrix-column).
- A row matrix is also a rectangular matrix.
- The transpose of a row matrix is a [column](#matrix-column) matrix.
- The row matrix can be added or subtracted to only a row matrix of the same order or size.
- A row matrix can be multiplied with only a [column](#matrix-column) matrix.
- The numerous [columns](#matrix-column) based on the number of elements in the matrix.


## <a name="matrix-column"></a> **Column Matrix**  

**Column matrix** is an arrangement of numbers (*elements*) that are arranged in a vertically manner. A column matrix has only one column with multiple [rows](#matrix-row). The order of a column matrix is ​​`n x 1`, and it has `n` [rows](#matrix-row).  

**Example:**
```
  Col 2   Col 4
     ↑       ↑
[1,  2,  3,  4]
 ↓       ↓
Col 1   Col 3     Total columns = 4
```

```
  Col 2     Col n
     ↑       ↑
[1,  2,  3,  n]
[6,  2,  9,  n]
[0, -1,  0,  n]
 ↓       ↓
Col 1   Col 3
```

### <a name="prop-column-matrix"></a> Properties of Column Matrix

- A column matrix has a numerous [rows](#matrix-row).
- A column matrix is also a rectangular matrix.
- The transpose of a column matrix is a [row](#matrix-row) matrix.
- The column matrix can be added or subtracted to only a column matrix of the same order or size.
- A column matrix can be multiplied with only a [row](#matrix-row) matrix.
- The numerous [rows](#matrix-row) based on the number of elements in the matrix.


## <a name="matrix-order"></a> **Order of Matrix**

The order of a matrix denotes the arrangement of elements as number of [rows](#matrix-row) and [columns](#matrix-column) in a matrix. So, it's known as dimension of a matrix. If a matrix has `m` rows and `n` columns, then the matrix order is `m x n` (*also pronounced '`m` by `n`'*), which can be written <code>A<sub>mn</sub></code>.  

**Example:**
```
M = [1, 6, 9, 0, 1]
    [3, 0, 2, 4, 7]
```
Matrix above can be written <code><b>M</b><sub>25</sub></code>. It's because **M** matrix has 2 rows and 5 columns.

# <a name="matrix-operations"></a> **Matrix Operations**

**Matrix operations** include the **arithmetic operations** of addition, subtraction, multiplication of matrices. Also, we can find the transpose and inverse of a matrix, which can also be included as operations on matrices. The **matrix operations** help in combining two or more matrices into a single matrix.  
The **arithmetic operations** of addition, subtraction, multiplication can also be performed on matrices.

## <a name="matrix-add"></a> Addition

To add two matrices, they must have the same dimensions (the same number of [rows](#matrix-row) and [columns](#matrix-column)).
The **addition** is performed by adding the corresponding elements of the matrices.

**Example:**
```
[1, 2]     [5, 6]     [6, 8]
[3, 4]  +  [7, 8]  =  [10, 12]
```

## <a name="matrix-sub"></a> Subtraction

Similar to [addition](#matrix-add), two matrices can be subtracted if they have the same dimensions.
**Subtraction** is performed by subtracting the corresponding elements of the matrices.

**Example:**
```
[1, 2]     [5, 6]     [-4, -4]
[3, 4]  -  [7, 8]  =  [-4, -4]
```

## <a name="matrix-mult"></a> Multiplication

In terms of the numbers of matrices involved, there are two main types of **matrix multiplication**:

### <a name="mult-scalar"></a> Multiplication by a scalar

This type involves multiplying each element of matrix by a **scalar** (a single number).
It is a simple operation that scales the entire matrix by the **scalar** value. The resulting matrix has the same dimensions as the original matrix.

**Example:**
```
[1, 2]           [2, 4]
[3, 4]  *  2  =  [6, 8]
```

### <a name="mult-matrices"></a> Multiplication of two matrices

This type involves multiplying two matrices together. It is more complex operation that combines the [rows](#matrix-row) of the first matrix with the [columns](#matrix-column) of the second matrix. The resulting matrix has dimensions (`m x p`), where `m` is the number of [rows](#matrix-row) in the first matrix and `p` is the number of [columns](#matrix-column) in the second matrix. The number of [columns](#matrix-column) in the first matrix must be equal to the number of [rows](#matrix-row) in the second matrix.

**Example:**
```
[1, 2]     [3, 4]     [1*3+2*7, 1*4+2*8]     [17, 20] 
[5, 6]  *  [7, 8]  =  [5*3+6*7, 5*4+6*8]  =  [57, 68]
```

Please note the **matrix multiplication** is not commutative, which means the order of multiplication matters. That is, for matrices **`A`** and **`B`**, it is not true that **`A x B`** is always equal to **`B x A`**. It is important to note that there are special cases where **`A x B`** can be equal to **`B x A`**. One such case is when **`A`** and **`B`** are square matrices of the same size and they commute, which means that **`A x B = B x A`**. 


## <a name="transpose-matrix"></a> Transposition

The **transpose of a matrix** is obtained by changing the [rows](#matrix-row) into [columns](#matrix-column) and [columns](#matrix-column) into [rows](#matrix-row) for a given matrix. Which means it switches [row](#matrix-row) and [column](#matrix-column) indices of the matrix by producing another matrix, and the transposed matrix is often denoted by <code><b>A</b><sup>T</sup></code>, <code><b>A</b><sup>t</sup></code>, or <code><b>A</b><sup>tr</sup></code>. The **transpose of a matrix** was introduced in **1858** by the **British** mathematician, [**Arthur Cayley**](https://en.wikipedia.org/wiki/Arthur_Cayley).  
> **Note:** Repeating the process to transposed matrix will reset their elements position to original position.  
> And it can be denoted by <code>(<b>A</b><sup>T</sup>)<sup>T</sup></code>.

**Example:**
<pre>
A = [1, 4, 7]
    [6, 8, 5]

A<sup>T</sup> = [1, 6]
     [4, 8]
     [7, 5]
</pre>
