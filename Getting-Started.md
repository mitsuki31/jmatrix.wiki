### Table of Contents

- [Make's Rules](#make-cmd-list)
- [Maven's Profiles](#maven-profile-list)
- [Build the Project](#build-project)
    - [Build Using Make](#make-build)
        + [Activating Verbose Output](#verbose-manual)
        + [Include the Source Files](#include-src_manual)
    - [Build Using Maven](#maven-build)
        + [Include the Source Files](#include-src_manual-maven)
- [How to Use the JAR File?](#jar-usage)

# Getting Started

If you're new to **JMatrix** project and want to build the project with different **Java** version, this page will help you get up and running quickly.

---

## <a name="make-cmd-list" /> Make's Rules

|    **Rule Name**     |  **Description**  |
|:--------------------:|-------------------|
| `help` | Prints the help message and list of rules. |
| `compile` | Compiles all the source files (`.java`). |
| `package` | Creates the archived package of compiled classes. |
| `build-docs` | Generates the HTML pages of javadocs. |
| `usage` | Prints the tree representing example usages for build the project. |
| `check-verbose` | Checks whether the verbose status is `ACTIVATED` or `DEACTIVATED`. |
| `clean` | Cleans up the working directories thoroughly. |
| `cleanbin` | Cleans the compiled classes only. |
| `cleandocs` | Cleans the generated HTML documentation pages. |


## <a name="make-opt-list" /> Make's Options

| **Option Name** |   **Description**   | **Type** | **Default Value** |
|:---------------:|---------------------|:--------:|:-----------------:|
| `FLAGS` | Append flags or options to specific rule (⚠️ Experimental option). | `string` | `""` |
| `INCLUDE_SRC` | Whether to include the source files while packaging (Only for `package` rule). | `boolean` | `false` |
| `LINT` | Whether to invoke the linter during the compilation. | `boolean` | `false` |
| `VERBOSE` | Whether to activate the verbose output for debugging (Only `build-docs` rule that supported verbose mode `all`, [more details](https://github.com/mitsuki31/jmatrix/pull/57)). | `boolean` \| `string` | `false` |


## <a name="maven-profile-list" /> Maven's Profiles

|  **Profile Name**  |  **Description**  |
|:------------------:|-------------------|
| `include-src`      | Includes the source files while packaging. |
| `lint`             | Invokes the linter during the compilation and Javadoc generation. |


For list of [Maven][maven] built-in commands, please refer to [this website](https://maven.apache.org/guides/getting-started/index.html).

---

## <a name="build-project" /> Build the Project

Before build the project, the first thing that need to do is clone the repository.

```bash
git clone https://github.com/mitsuki31/jmatrix.git
```

> [!IMPORTANT]  
> Branch `master` is always up-to-date but it looks *dirty* (some new features may unstable),
> if you want stable version, use the latest version instead.

You can also check the latest release [here](https://github.com/mitsuki31/jmatrix/releases/latest).

### <a name="make-build" /> Build using Make

```bash
make [options] [...] [arguments]
make [options] VERBOSE[=<bool>] INCLUDE_SRC[=<bool>]
```

1. Compile all the source files
    ```bash
    make compile
    ```
    All the source files are located in `"src/main/java/"` directory relative to project's root directory. And the generated class files typically will be stored in `"target/classes/"` directory.

2. Packaging and archiving all generated class files into JAR file
    ```bash
    make package
    ```
    Generated JAR file would be in `"target/"` directory.

3. Clear all generated class files (_Optional_)
    ```bash
    make cleanbin
    ```
    This option is to clean `"target/classes/"` recursively only and will never remove the generated JAR file neither other directories.


#### <a name="verbose-manual" /> Activating Verbose Output

**Syntax:**
```bash
export VERBOSE[=<boolean>] && make [options] [...] [arguments]
make [options] VERBOSE[=<bool>]
```

- Activate

  1. Use `export` keyword
    ```bash
    export VERBOSE=true
    ```

  2. Place it as arguments
    ```bash
    make [options] VERBOSE=true
    ```

- Deactivate
  ```bash
  export VERBOSE=false
  VERBOSE=false
  ```

  > 💡 **Tips:**
  > You can use `VERBOSE=` to deactivate it, without using `export` and specify `value` anymore.
  > It because you have already export `VERBOSE` variable when you activate it, and `Make`
  > only checks value of `VERBOSE` variable when it's equivalents to `true`.

#### <a name="include-src_manual" /> Include the Source Files

**Syntax:**
```bash
make [options] INCLUDE_SRC[=<bool>]
```

This option is useful to generate a JAR file containing all source files. When using this option
the build system will generated two JAR files, they are:
- `jmatrix-<VERSION>.jar` (contains compiled source files `.class`)
- `jmatrix-<VERSION>-sources.jar` (contains uncompiled source files `.java`)

```bash
make [options] INCLUDE_SRC=true
```

> [!NOTE]  
> This option was required only by `package` rule, it will be ignored for other rules.
> For example:
> ```bash
> make package INCLUDE_SRC=true
> ```

---

You can also combine the Make's rules along with the options as long as you want. For example:  
```bash
make check-verbose package cleanbin VERBOSE=true INCLUDE_SRC=true
```


### <a name="maven-build" /> Build using Maven

1. Compile all the source files
    ```bash
    mvn compile
    ```
2. Packaging and archiving all generated class files to JAR file
    ```bash
    mvn package
    ```
3. Install as Maven local repository (_Optional_)
    ```bash
    mvn install
    ```

#### <a name="include-src_manual-maven" /> Include the Source Files

This option is useful to generate a JAR file containing all source files. When using this option
the build system will generated two JAR files, they are:
- `jmatrix-<VERSION>.jar` (contains compiled source files `.class`)
- `jmatrix-<VERSION>-sources.jar` (contains uncompiled source files `.java`)

```bash
mvn package -P include-src
```

### <a name="jar-usage" /> How to Use the JAR File?

It's very simple, the only need to do is:  
- Compile the Program
  ```bash
  javac -cp jmatrix.jar MyProgram.java
  ```
  Use `-cp` or `-classpath` switch to tell `javac` to compile the program with specific path to class files or JAR file.
- Run the Program
  ```bash
  java -cp jmatrix.jar:. MyProgram
  ```
  Use colon (`:`) after JAR file (or classes directory) name to tell `java` to include specific directory when searching for class files.
  > For Windows users, you might need to use semicolon (`;`) instead and enclosed it with double quotes.
  >
  > For example:
  >
  > ```pwsh
  > java -cp "<jar_file>;." MyProgram
  > ```

Here's a detailed guide on how to use JAR file:

- Create an example program  
  Let's assume that the `MyProgram.java` file is located in `"test/"` directory.
  But your current directory was in the parent directory of `"test/"` directory along with the JAR file.
  ```console
  .
  ├── test
  │     └── MyProgram.java
  └── jmatrix.jar
  ```

  ```java
  // MyProgram.java
  package test;

  import com.mitsuki.jmatrix.Matrix;

  public class MyProgram {
      public static void main(String[] args) {
          double[][] a = { {6, 7}, {1, 9}, {8, 0} };
          Matrix m = new Matrix(a);
          m.prettyDisplay();
      }
  }
  ```

- Compile the program
  ```bash
  javac -cp jmatrix.jar test/MyProgram.java
  ```

- Run the program
  * UNIX
    ```bash
    java -cp jmatrix.jar:test/ MyProgram
    ```

  * Windows
    ```pwsh
    java -cp "jmatrix.jar;test\" MyProgram
    ```

  In code above the `package test;` has been declared, so the correct way is using code below to run the program.
  * UNIX
    ```bash
    java -cp jmatrix.jar:. test.MyProgram
    ```

  * Windows
    ```pwsh
    java -cp "jmatrix.jar;." test.MyProgram
    ```
    
  The output from the example above will looks like this:
  ```console
       [1]  [2]
  [1]  6.0  7.0
  [2]  1.0  9.0
  [3]  8.0  0.0
  ```

## See Also

- [GNU Make][make]
- [Maven][maven]
- [Git Bash][git_bash]



<!-- OTHER LINKS -->
[maven]: https://maven.apache.org/
[make]: https://www.gnu.org/software/make/
[git_bash]: https://git-scm.com/

<!-- WIKIPEDIA LINKS -->
[pwsh-wiki]: https://en.m.wikipedia.org/wiki/PowerShell#

[cmd-wiki]: https://en.m.wikipedia.org/wiki/Cmd.exe#

