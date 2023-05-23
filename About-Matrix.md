# <a name="what-matrix"></a> **What is Matrix?**

In [mathematics](https://en.wikipedia.org/wiki/Mathematics), a matrix is a [rectangular](https://en.wikipedia.org/wiki/Rectangle) [array](https://en.wikipedia.org/wiki/Array_variable) or table of numbers, arranged in rows and columns, and enclosed by brackets `( )` or square brackets `[ ]`, which is used to represent a [mathematical object](https://en.wikipedia.org/wiki/Mathematical_object) or a property of such an object. Numbers arranged in a matrix are called matrix **elements** or **entries**.  
Matrices are usually symbolized using upper-case letters, while the corresponding lower-case letters, with two subscript indices.  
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
Matrix above can be written <code>M<sub>25</sub></code>. It's because **M** matrix has 2 rows and 5 columns.

# <a name="matrix-operations"></a> **Matrix Operations**

Matrix operations include the arithmetic operations of addition, subtraction, multiplication of matrices. Also, we can find the transpose and inverse of a matrix, which can also be included as operations on matrices. The matrix operations help in combining two or more matrices into a single matrix.

## <a name="matrix-add"></a> Addition


