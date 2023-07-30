# <a name="what-matrix" /> **What is Matrix?**

&nbsp; &nbsp; In [mathematics][math-wiki], a matrix is a [rectangular][rect-wiki] [array][array-wiki] or table of numbers, arranged in [rows](#matrix-row) and [columns](#matrix-column), and enclosed by brackets `( )` or square brackets `[ ]`, which is used to represent a [mathematical object][mathobj-wiki] or a property of such an object. Numbers arranged in a matrix are called matrix's **elements** or **entries**.  
Matrices are usually symbolized using upper-case letters, while the corresponding lower-case letters, with two subscript indices. Matrices are widely used in various fields, including [mathematics][math-wiki], [computer science][computer_science-wiki], [physics][physics-wiki], and [engineering][engineering-wiki], to represent and manipulate data.  
> Upper-case letters ($A$ - $Z$) is to represent the matrix itself.  
> Lower-case letters with subscripts ($a_{m,n}$ or $a_{mn}$) is to represent the entry indices.

```math
\begin{matrix}
  \\ ^{m_1} \\ ^{m_2} \\ \vdots \\ ^{m_\infty}
\end{matrix} \hspace{-0.2em}

\begin{matrix}
  \\ \left [ \begin{matrix} \\ \\ \\ \\ \\ \end{matrix} \right.
\end{matrix}

\begin{matrix}
  _{n_1} & _{n_2} & \cdots & _{n_\infty} \\ \hline
  a_{1,1} & a_{1,2} & \cdots & a_{1,n} \\
  a_{2,1} & a_{2,2} & \cdots & \vdots \\
  \vdots  & \vdots  & \ddots & \vdots \\
  a_{m,1} & a_{m,2} & \cdots & a_{m,n}
\end{matrix}

\begin{matrix}
  \\ \left. \begin{matrix} \\ \\ \\ \\ \\ \end{matrix} \right ]
\end{matrix}
```

&nbsp; &nbsp; Matrix algebra is frequently implemented in [geometry][geo-wiki] to express and represent [geometric transformations][geo_transform-wiki] (such as [rotations][rotations-wiki] as well as coordinate changes.
Plenty of computational issues in [numerical analysis][numerical_analysis-wiki] are tackled by simplifying them to matrix computations, which frequently involve calculating with matrices of enormous scale. Matrices are employed in almost every branch of [mathematics][math-wiki] and [science][science-wiki], either directly or indirectly through [geometry][geo-wiki] and [numerical analysis][numerical_analysis-wiki].



<!-- ::::::: ROW MATRIX ::::::: -->

## <a name="matrix-row" /> **Matrix Row**  

&nbsp; &nbsp; **Row matrix** is arrangement of numbers (*elements*) that are arranged in a horizontally manner. A row matrix has only one row with multiple [columns](#matrix-column).  
The row matrix order is $1 \times n$, and has $n$ [columns](#matrix-column).  

```math
\begin{bmatrix}
  a_{1,1} \\
  a_{2,1} \\
  a_{3,1} \\
  \vdots \\
  a_{m,1}
\end{bmatrix}
\hspace{3pt}
\begin{matrix}
  \to \text{row } 1 \\
  \to \text{row } 2 \\
  \to \text{row } 3 \\
  \\
  \to \text{row } m
\end{matrix}
```


### <a name="prop-row-matrix" /> Properties of Matrix Row

- A row matrix consists of numerous [columns](#matrix-column).
- A row matrix also acts as a rectangular matrix.
- A [column](#matrix-column) matrix is the [transpose](./Matrix-Operations#transpose-matrix) of a row matrix.
- Only row matrices of similar [order](#matrix-order) or size are allowed to operate [addition](./Matrix-Operations#matrix-add) or [subtraction](./Matrix-Operations#matrix-sub).
- A row matrix is only capable of being [multiplied](./Matrix-Operations#matrix-mult) by a [column](#matrix-column) matrix.
- The numerous [columns](#matrix-column) are according to how many elements there are in the matrix.



<!-- ::::::: COLUMN MATRIX ::::::: -->

## <a name="matrix-column" /> **Matrix Column**

&nbsp; &nbsp; **Column matrix** is an arrangement of numbers (*elements*) that are arranged in a vertically manner. A column matrix has only one column with multiple [rows](#matrix-row).  
The order of a column is $m \times 1$, and has $m$ [rows](#matrix-row).  

```math
\begin{matrix}
  \\ \left[ \right.
\end{matrix}
\begin{matrix}
  \text{column } 1 & \text{column } 2 & \text{column } 3 & \cdots & \text{column } n \\ \hline
  a_{1,1} & a_{1,2} & a_{1,3} & \cdots & a_{1,n}
\end{matrix}
\begin{matrix}
  \\ \left. \right]
\end{matrix}
```


### <a name="prop-column-matrix" /> Properties of Matrix Column

- A column matrix consists of numerous [rows](#matrix-row).
- A column matrix also acts as a rectangular matrix.
- A [row](#matrix-row) matrix is the [transpose](./Matrix-Operations#transpose-matrix) of a column matrix.
- Only column matrices of similar [order](#matrix-order) or size are allowed to operate [addition](./Matrix-Operations#matrix-add) or [subtraction](./Matrix-Operations#matrix-sub).
- A column matrix is only capable of being [multiplied](./Matrix-Operations#matrix-mult) by a [row](#matrix-row) matrix.
- The numerous [rows](#matrix-row) are according to how many elements there are in the matrix.



<!-- ::::::: MATRIX ORDER ::::::: -->

## <a name="matrix-order" /> **Matrix Order**

&nbsp; &nbsp; The **order of a matrix** refers to the arrangement of elements in terms of the number of [rows](#matrix-row) and [columns](#matrix-column) present in the matrix, also known as the **dimensions** of the matrix.

If a matrix has $m$ rows and $n$ columns, its matrix order is represented as $m \times n$ (also read as "$m$ by $n$"), and it can be denoted as $A_{m,n}$.

For example, let's consider matrix below:

```math
M =
 \begin{bmatrix}
   m_{1,1} & m_{1,2} & m_{1,3} & m_{1,4} & m_{1,5} \\
   m_{2,1} & m_{2,2} & m_{2,3} & m_{2,4} & m_{2,5}
 \end{bmatrix}
```

The matrix above can be written as $M_{2,5}$. This is because the matrix $M$ has $2$ rows and $5$ columns, as indicated by the subscript $2$ and $5$, respectively.


---


See Also
--------

- [Matrix Operations](./Matrix-Operation.md)
- "[Matrix Theory][matrix_theory-wiki]"
- "[Linear Algebra][linear_algebra-wiki]"


<!-- WIKIPEDIA LINKS -->
[array-wiki]: https://en.wikipedia.org/wiki/Array_variable
[computer_science-wiki]: https://en.m.wikipedia.org/wiki/Computer_science
[engineering-wiki]: https://en.m.wikipedia.org/wiki/Engineering
[geo-wiki]: https://en.m.wikipedia.org/wiki/Geometry
[geo_transform-wiki]: https://en.m.wikipedia.org/wiki/Geometric_transformation
[linear_algebra-wiki]: https://en.m.wikipedia.org/wiki/Linear_algebra
[math-wiki]: https://en.wikipedia.org/wiki/Mathematics
[mathobj-wiki]: https://en.wikipedia.org/wiki/Mathematical_object
[matrix_theory-wiki]: https://en.m.wikipedia.org/wiki/Matrix_theory_(physics)
[numerical_analysis-wiki]: https://en.m.wikipedia.org/wiki/Numerical_analysis
[physics-wiki]: https://en.m.wikipedia.org/wiki/Physics
[rect-wiki]: https://en.wikipedia.org/wiki/Rectangle
[rotations-wiki]: https://en.m.wikipedia.org/wiki/Rotation_(mathematics)
[science-wiki]: https://en.m.wikipedia.org/wiki/Science
