## Welcome to JMatrix wikis!

Here you can see all documentations about **JMatrix**, how to build the project, usage, and more.
In this **JMatrix** wikis, it also provides about matrix and some basic matrix operations.

### Table of Contents
<details><summary><a href="./Getting-Started">Getting Started</a></summary>

  - [Make's Rules](./Getting-Started#make-cmd-list)
  - [Maven's Profiles](./Getting-Started#maven-profile-list)
  - [Build the Project](./Getting-Started#build-project)
    * [Build Using Makefile](./Getting-Started#make-build)
      + [Activating Verbose Output](./Getting-Started#verbose-manual)
      + [Include the Source Files](./Getting-Started#include-src_manual)
    * [Build Using Maven](./Getting-Started#maven-build)
      + [Include the Source Files](./Getting-Started#include-src_manual-maven)
    * [How to Use JAR File?](./Getting-Started#jar-usage)
</details>

<details><summary><a href="./Introduction-to-Matrix">Introduction to Matrix</a></summary>

  - [What is Matrix?](./Introduction-to-Matrix#what-matrix)
    * [Row Matrix](./Introduction-to-Matrix#matrix-row)
      + [Properties of Row Matrix](./Introduction-to-Matrix#prop-row-matrix)
    * [Column Matrix](./Introduction-to-Matrix#matrix-column)
      + [Properties of Column Matrix](./Introduction-to-Matrix#prop-column-matrix)
    * [Order of Matrix](./Introduction-to-Matrix#matrix-order)
</details>

<details><summary><a href="./Matrix-Operations">Matrix Operations</a></summary>

  - [Addition](./Matrix-Operations#matrix-add)
    * [Properties of Matrix Addition](./Matrix-Operations#prop-matrix-add)
  - [Subtraction](./Matrix-Operations#matrix-sub)
    * [Properties of Matrix Subtraction](./Matrix-Operations#prop-matrix-sub)
  - [Multiplication](./Matrix-Operations#matrix-mult)
    * [Scalar Multiplication](./Matrix-Operations#mult-scalar)
      + [Properties of Scalar Multiplication](./Matrix-Operations#prop-mult-scalar)
    * [Matrix Multiplication](./Matrix-Operations#mult-matrices)
  - [Transposition](./Matrix-Operations#transpose-matrix)
</details>


## About JMatrix

**JMatrix** is a **Java** library designed to simplify matrix operations.
It provides a set of intuitive methods to perform common matrix operations with ease.

With **JMatrix**, you can create matrices of various dimensions, initialize them with values, and perform operations such as addition, subtraction, multiplication, and transposition. It supports both square and rectangular matrix.

**JMatrix** provides basic matrix operations, such as:
* [Addition](./Matrix-Operations#matrix-add)
* [Subtraction](./Matrix-Operations#matrix-sub)
* [Multiplication](./Matrix-Operations#matrix-mult)
* [Transposition](./Matrix-Operations#transpose-matrix)
* *(more operations will be added soon)*

More details about matrix you can refer to "[Introduction to Matrix](./Introduction-to-Matrix)" section,
or if you want to know about basic matrix operations you can refer to "[Matrix Operations](./Matrix-Operations)" section.

---

You can build the **JMatrix** by yourself if you want to make it supports different **Java** version (such the latest version),
the project can be easily to build by using [Maven] or you can also use [Make].  
> :grey_exclamation: **Note:** If you want to build using [Make], make sure you've installed the following programs:  
> - [Python] (min. version 3.7)
> - [Git Bash] (latest version)
>
> For Windows user, it's recommended to install and use [Git Bash] as shell environment.
> This is because the `Makefile` itself only supported **Bash** language.

For more details about build the project, you can refer to "[Build the Project](./Getting-Started#build-project)" section.


[Maven]: https://maven.apache.org/
[Make]: https://www.mingw-w64.org/downloads/
[Python]: https://www.python.org
[Git Bash]: https://git-scm.com/downloads
