# <a name="what-matrix" /> **What is Matrix?**

&nbsp; &nbsp; In [mathematics](https://en.wikipedia.org/wiki/Mathematics), a matrix is a [rectangular](https://en.wikipedia.org/wiki/Rectangle) [array](https://en.wikipedia.org/wiki/Array_variable) or table of numbers, arranged in rows and columns, and enclosed by brackets `( )` or square brackets `[ ]`, which is used to represent a [mathematical object](https://en.wikipedia.org/wiki/Mathematical_object) or a property of such an object. Numbers arranged in a matrix are called matrix **elements** or **entries**.  
Matrices are usually symbolized using upper-case letters, while the corresponding lower-case letters, with two subscript indices. Matrices are widely used in various fields, including mathematics, computer science, physics, and engineering, to represent and manipulate data.  
> Upper-case letters ($A$ - $Z$) is to represent the matrix itself.  
> Lower-case letters with subscripts ($a_{m,n}$ or $a_{mn}$) is to represent the entry indices.

## <a name="matrix-row" /> **Row Matrix**  

&nbsp; &nbsp; **Row matrix** is arrangement of numbers (*elements*) that are arranged in a horizontally manner. A row matrix has only one row with multiple [columns](#matrix-column).  
The row matrix order is $1 \times n$, and has $n$ [columns](#matrix-column).  

```math
 \begin{bmatrix}
   a_{1,1} & \cdots & a_{1,n} \\
   a_{2,1} & \cdots & a_{2,n} \\
   \vdots & \ddots & \vdots  \\
   a_{m,n} & \cdots & a_{m,n} 
 \end{bmatrix}
```


### <a name="prop-row-matrix" /> Properties of Row Matrix

- A row matrix has numerous [columns](#matrix-column).
- A row matrix is also a rectangular matrix.
- The transpose of a row matrix is a [column](#matrix-column) matrix.
- The row matrix can be added or subtracted to only a row matrix of the same order or size.
- A row matrix can be multiplied with only a [column](#matrix-column) matrix.
- The numerous [columns](#matrix-column) based on the number of elements in the matrix.


## <a name="matrix-column" /> **Column Matrix**  

&nbsp; &nbsp; **Column matrix** is an arrangement of numbers (*elements*) that are arranged in a vertically manner. A column matrix has only one column with multiple [rows](#matrix-row).  
The order of a column is $m \times 1$, and has $m$ [rows](#matrix-row).  

```math
 \begin{bmatrix}
   a_{1,1} & a_{1,2} & a_{1,3} & \cdots & a_{m,n} \\
   \vdots & \vdots & \vdots & \ddots & \vdots \\
   a_{m,1} & a_{m,2} & a_{m,3} & \cdots & a_{m,n}
 \end{bmatrix}
```


### <a name="prop-column-matrix" /> Properties of Column Matrix

- A column matrix has a numerous [rows](#matrix-row).
- A column matrix is also a rectangular matrix.
- The transpose of a column matrix is a [row](#matrix-row) matrix.
- The column matrix can be added or subtracted to only a column matrix of the same order or size.
- A column matrix can be multiplied with only a [row](#matrix-row) matrix.
- The numerous [rows](#matrix-row) based on the number of elements in the matrix.


## <a name="matrix-order" /> **Order of Matrix**

&nbsp; &nbsp; The order of a matrix denotes the arrangement of elements as number of [rows](#matrix-row) and [columns](#matrix-column) in a matrix. So, it's known as dimension of a matrix. If a matrix has $m$ rows and $n$ columns, then the matrix order is $m \times n$ (*also pronounced* $m$ by $n$), which can be written $A_{m,n}$.  
For example, let's consider matrix below:

```math
M =
 \begin{bmatrix}
   m_{1,1} & m_{1,2} & m_{1,3} & m_{1,4} & {1,5} \\
   m_{2,1} & m_{2,2} & m_{2,3} & m_{2,4} & {2,5}
 \end{bmatrix}
```

Matrix above can be written $M_{2,5}$. It's because matrix $M$ has $2$ rows and $5$ columns.


---

# See Also

- [Matrix Operations](./Matrix-Operation.md)
