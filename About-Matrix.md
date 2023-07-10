# <a name="what-matrix"></a> **What is Matrix?**

In [mathematics](https://en.wikipedia.org/wiki/Mathematics), a matrix is a [rectangular](https://en.wikipedia.org/wiki/Rectangle) [array](https://en.wikipedia.org/wiki/Array_variable) or table of numbers, arranged in rows and columns, and enclosed by brackets `( )` or square brackets `[ ]`, which is used to represent a [mathematical object](https://en.wikipedia.org/wiki/Mathematical_object) or a property of such an object. Numbers arranged in a matrix are called matrix **elements** or **entries**.  
Matrices are usually symbolized using upper-case letters, while the corresponding lower-case letters, with two subscript indices. Matrices are widely used in various fields, including mathematics, computer science, physics, and engineering, to represent and manipulate data.  
> Upper-case letters ($A$ - $Z$) is to represent the matrix itself.  
> Lower-case letters with subscripts ($a_{m,n}$ or $a_{mn}$) is to represent the entry indices.

## <a name="matrix-row"></a> **Row Matrix**  

**Row matrix** is arrangement of numbers (*elements*) that are arranged in a horizontally manner. A row matrix has only one row with multiple [columns](#matrix-column).  
The row matrix order is $1 \times n$, and has $n$ [columns](#matrix-column).  

```math
 \begin{bmatrix}
   a_{1,1} & \cdots & a_{1,n} \\
   a_{2,1} & \cdots & a_{2,n} \\
   \vdots & \ddots & \vdots  \\
   a_{m,n} & \cdots & a_{m,n} 
 \end{bmatrix}
```


### <a name="prop-row-matrix"></a> Properties of Row Matrix

- A row matrix has numerous [columns](#matrix-column).
- A row matrix is also a rectangular matrix.
- The transpose of a row matrix is a [column](#matrix-column) matrix.
- The row matrix can be added or subtracted to only a row matrix of the same order or size.
- A row matrix can be multiplied with only a [column](#matrix-column) matrix.
- The numerous [columns](#matrix-column) based on the number of elements in the matrix.


## <a name="matrix-column"></a> **Column Matrix**  

**Column matrix** is an arrangement of numbers (*elements*) that are arranged in a vertically manner. A column matrix has only one column with multiple [rows](#matrix-row). The order of a column is $m \times 1$, and has $m$ [rows](#matrix-row).  

```math
 \begin{bmatrix}
   a_{1,1} & a_{1,2} & a_{1,3} & \cdots & a_{m,n} \\
   \vdots & \vdots & \vdots & \ddots & \vdots \\
   a_{m,1} & a_{m,2} & a_{m,3} & \cdots & a_{m,n}
 \end{bmatrix}
```


### <a name="prop-column-matrix"></a> Properties of Column Matrix

- A column matrix has a numerous [rows](#matrix-row).
- A column matrix is also a rectangular matrix.
- The transpose of a column matrix is a [row](#matrix-row) matrix.
- The column matrix can be added or subtracted to only a column matrix of the same order or size.
- A column matrix can be multiplied with only a [row](#matrix-row) matrix.
- The numerous [rows](#matrix-row) based on the number of elements in the matrix.


## <a name="matrix-order"></a> **Order of Matrix**

The order of a matrix denotes the arrangement of elements as number of [rows](#matrix-row) and [columns](#matrix-column) in a matrix. So, it's known as dimension of a matrix. If a matrix has $m$ rows and $n$ columns, then the matrix order is $m \times n$ (*also pronounced* $m$ by $n$), which can be written $A_{m,n}$.  

```math
M =
 \begin{bmatrix}
   1 & 6 & 9 & 0 & 1 \\
   3 & 0 & 2 & 4 & 7
 \end{bmatrix}
```
Matrix above can be written $M_{2,5}$. It's because $M$ matrix has 2 rows and 5 columns.

---

# <a name="matrix-operations"></a> **Matrix Operations**

**Matrix operations** include the **arithmetic operations** of addition, subtraction, multiplication of matrices. Also, we can find the transpose and inverse of a matrix, which can also be included as operations on matrices. The **matrix operations** help in combining two or more matrices into a single matrix.  
The **arithmetic operations** of addition, subtraction, multiplication can also be performed on matrices.

## <a name="matrix-add"></a> Addition

**Matrix addition** is an operation performed on two matrices with the same dimensions, where each corresponding element in the matrices is added together to form a new matrix. The resulting matrix will have the same dimensions as the original matrices.  

<a name="prop-matrix-add"></a>**Properties of Matrix Addition:**

- <u>**Closure Property**</u>  
  &nbsp; &nbsp; The matrices can performs the matrix addition, if and only if the order or dimensions (the number of rows and columns)
  of the matrices are equal. The addition for matrices with different sizes are not defined.

- <u>**Commutative Property**</u>  
  &nbsp; &nbsp; If $A$ and $B$ are two matrices of the same order, such as $m \times n$,
  the addition of the two matrices is commutative, meaning that...
```math
A + B \equiv B + A
```

- <u>**Associative Property**</u>  
  &nbsp; &nbsp; If the three matrices $A$, $B$, and $C$ are all of the same order, such as $m \times n$,
  then the addition of the three matrices is associative, that is...
```math
A + (B + C) \equiv (A + B) + C
```

- <u>**Additive Identity**</u>  
  &nbsp; &nbsp; There is an identity element for every matrix of size $m \times n$. As a result, if $A$ is an order matrix of size $m$ by $n$,
  then its additive identity will be a zero matrix of the same order, so that...
```math
A + O = A
```
```math
\mathsf{Where} \; O \rightarrow \mathsf{additive} \: \mathsf{identity.}
```

- <u>**Additive Inverse**</u>  
  &nbsp; &nbsp; If $A$ is any matrix of order $m \times n$, then $B (= -A)$
  of the same order will be $A$'s additive inverse, so that $A + B = O$.
  Consequently, a zero matrix is produced by adding a matrix and its additive inverse.


**Formula of Matrix Addition:**

```math
A + B = [a_{ij}]_{m \times n} + [b_{ij}]_{m \times n} = [a_{ij} + b_{ij}]_{m \times n}
```


**Example:**

- Square Matrix

```math
 \begin{bmatrix}
   a_{1,1} & a_{1,2} \\
   a_{2,1} & a_{2,2}
 \end{bmatrix}

 +

 \begin{bmatrix}
   b_{1,1} & b_{1,2} \\
   b_{2,1} & b_{2,2}
 \end{bmatrix}
```

$$ \Downarrow $$

```math
 \begin{bmatrix}
   a_{1,1} + b_{1,1} & a_{1,2} + b_{1,2} \\
   a_{2,1} + b_{2,1} & a_{2,2} + b_{2,2}
 \end{bmatrix}
```

- Rectangular Matrix

```math
 \begin{bmatrix}
   a_{1,1} & a_{1,2} \\
   a_{2,1} & a_{2,2} \\
   a_{3,1} & a_{3,2}
 \end{bmatrix}

 +

 \begin{bmatrix}
   b_{1,1} & b_{1,2} \\
   b_{2,1} & b_{2,2} \\
   b_{3,1} & b_{3,2}
 \end{bmatrix}
```

$$ \Downarrow $$

```math
 \begin{bmatrix}
   a_{1,1} + b_{1,1} & a_{1,2} + b_{1,2} \\
   a_{2,1} + b_{2,1} & a_{2,2} + b_{2,2} \\
   a_{3,1} + b_{3,1} & a_{3,2} + b_{3,2}
 \end{bmatrix}
```

## <a name="matrix-sub"></a> Subtraction

Similar to [addition](#matrix-add), two matrices can be subtracted if they have the same dimensions, and its also have the same properties with the [matrix addition](#prop-matrix-add).  
**Subtraction** is performed by subtracting the corresponding elements of the matrices.

**Formula of Matrix Subtraction:**

```math
A - B = [a_{ij}]_{m \times n} - [b_{ij}]_{m \times n} = [a_{ij} - b_{ij}]_{m \times n}
```

<p align="center">Or</p>

```math
A - B = A + (-B)
```
> **Note:** $-B$ is the inverse of matrix $B$.  

In other words, that matrix subtraction is an addition of the inverse of a matrix to the given matrix.

**Example:**

- Square Matrix

```math
 \begin{bmatrix}
   a_{1,1} & a_{1,2} \\
   a_{2,1} & a_{2,2}
 \end{bmatrix}

 -

 \begin{bmatrix}
   b_{1,1} & b_{1,2} \\
   b_{2,1} & b_{2,2}
 \end{bmatrix}
```

$$ \Downarrow $$

```math
 \begin{bmatrix}
   a_{1,1} - b_{1,1} & a_{1,2} - b_{1,2} \\
   a_{2,1} - b_{2,1} & a_{2,2} - b_{2,2}
 \end{bmatrix}
```

- Rectangular Matrix

```math
 \begin{bmatrix}
   a_{1,1} & a_{1,2} \\
   a_{2,1} & a_{2,2} \\
   a_{3,1} & a_{3,2}
 \end{bmatrix}

 -

 \begin{bmatrix}
   b_{1,1} & b_{1,2} \\
   b_{2,1} & b_{2,2} \\
   b_{3,1} & b_{3,2}
 \end{bmatrix}
```

$$ \Downarrow $$

```math
 \begin{bmatrix}
   a_{1,1} - b_{1,1} & a_{1,2} - b_{1,2} \\
   a_{2,1} - b_{2,1} & a_{2,2} - b_{2,2} \\
   a_{3,1} - b_{3,1} & a_{3,2} - b_{3,2}
 \end{bmatrix}
```

## <a name="matrix-mult"></a> Multiplication

In terms of the numbers of matrices involved, there are two main types of **matrix multiplication**:

### <a name="mult-scalar"></a> Multiplication by a scalar

This type involves multiplying each element of matrix by a **scalar** (a single number).
It's a simple operation that scales the entire matrix by the **scalar** value. The resulting matrix has the same dimensions as the original matrix.

```math
 \begin{bmatrix}
   1 & 2 \\
   3 & 4 \\
   5 & 6 \\
   7 & 8
 \end{bmatrix}

 \times 2 =

 \begin{bmatrix}
   2 & 4 \\
   6 & 8 \\
   10 & 12 \\
   14 & 16
 \end{bmatrix}
```

### <a name="mult-matrices"></a> Multiplication of two matrices

This type involves multiplying two matrices together. It is more complex operation that combines the [rows](#matrix-row) of the first matrix with the [columns](#matrix-column) of the second matrix. The resulting matrix has dimensions ($m \times p$), where $m$ is the number of [rows](#matrix-row) in the first matrix and $p$ is the number of [columns](#matrix-column) in the second matrix. The number of [columns](#matrix-column) in the first matrix must be equal to the number of [rows](#matrix-row) in the second matrix.

```math
M =
 \begin{bmatrix}
   2 & -4 & 8 \\
   10 & 12 & -1 \\
   0 & -5 & -2 \\
   3 & 1 & 2
 \end{bmatrix}
```
```math
N =
 \begin{bmatrix}
   8 & 7 & 5 & -2 \\
   12 & -9 & -2 & 0 \\
   2 & -5 & 6 & 3
 \end{bmatrix}
```
```math
M \times N =
 \begin{bmatrix}
   -16 & 10 & 66 & 20 \\
   222 & -33 & 20 & -23 \\
   -64 & 55 & -2 & -6 \\
   40 & 2 & 25 & 0
 \end{bmatrix}
```

Please note the **matrix multiplication** is not commutative, which means the order of multiplication matters. That is, for matrices $A$ and $B$, it's not true that $A \times B$ is always equal to $B \times A$ (which means $A \times B \ne B \times A$). It's important to note that there are special cases where $A \times B$ can be equal to $B \times A$. One such case is when $A$ and $B$ are square matrices of the same size and they commute, which means that $A \times B = B \times A$. 


## <a name="transpose-matrix"></a> Transposition

The **transpose of a matrix** is obtained by changing the [rows](#matrix-row) into [columns](#matrix-column) and [columns](#matrix-column) into [rows](#matrix-row) for a given matrix. Which means it switches [row](#matrix-row) and [column](#matrix-column) indices of the matrix by producing another matrix, and the transposed matrix is often denoted by $A^{T}$, $A^{t}$, or $A^{tr}$. The **transpose of a matrix** was introduced in **1858** by the **British** mathematician, [**Arthur Cayley**](https://en.wikipedia.org/wiki/Arthur_Cayley).  
> **Note:** Repeating the process to transposed matrix will reset their elements position to original position.  
> And it can be denoted by $(A^{T})^{T}$.

```math
M =
 \begin{bmatrix}
   1 & 4 & 7 \\
   6 & 8 & 5
 \end{bmatrix}
```
```math
M^{T} =
 \begin{bmatrix}
   1 & 6 \\
   4 & 8 \\
   7 & 5
 \end{bmatrix}
```

In the example above, the rows and columns indices of matrix $M$ switched from $2 \times 3$ to $3 \times 2$.  
If the matrix performs transposition once again, the indices back to their original position.

```math
(M^{T})^{T} =
 \begin{bmatrix}
   1 & 4 & 7 \\
   6 & 8 & 5
 \end{bmatrix}
```
