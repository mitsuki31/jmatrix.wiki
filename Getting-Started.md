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

If you're new to **JMatrix** project and want to build the project with different **Java** version, this section will help you get up and running quickly.

---

## <a name="make-cmd-list" /> Make's Rules

|        Command       |    Description    |
|:---------------------|-------------------|
| _\*no args_ | Prints the help message and list of rules. |
| `compile` | Compiles all the source files (`.java`). |
| `package` | Creates the archived package of compiled classes. |
| `build-docs` | Generates the HTML pages of javadocs. |
| `usage` | Prints the tree representing example usages for build the project. |
| `check-verbose` | Checks whether the verbose status is `ACTIVATED` or `DEACTIVATED`. |
| `clean` | Cleans up the working directories thoroughly. |
| `cleanbin` | Cleans the compiled classes only. |
| `cleandocs` | Cleans the generated HTML documentation pages. |


## <a name="make-opt-list" /> Make's Options

|    Option    |     Description     |   Type   |
|:-------------|---------------------|----------|
| `FLAGS` | Append flags or options to specific command or rule (:warning: Experimental option). | String |
| `INCLUDE-SRC` | Whether to include the source files while packaging (Only for `package` rule). | Boolean |
| `LINT` | Whether to invoke the linter during the compilation. | Boolean |
| `VERBOSE` | Whether to activate the verbose output for debugging (Only `build-docs` rule that supported verbose mode `all`, [more details](https://github.com/mitsuki31/jmatrix/pull/57)). | Boolean, String |


## <a name="maven-profile-list" /> Maven's Profiles

|    Profile Name    |    Description    |
|:-------------------|-------------------|
| `include-src`      | Includes the source files while packaging. |


For list of [Maven][maven] commands, please refer to [this website](https://maven.apache.org/guides/getting-started/index.html).

---

## <a name="build-project" /> Build the Project

Before build the project, the first thing that need to do is clone the repository.
```bash
git clone https://github.com/mitsuki31/jmatrix.git
```
> :grey_exclamation: **Note:** Branch `master` is always get updated but it looks *dirty* (some new features may still buggy),
> if you want stable version, use the latest version instead.

You can also check the latest release [here](https://github.com/mitsuki31/jmatrix/releases/latest).

### <a name="make-build" /> Build using Make

```bash
make [options] [...] [arguments]
make [options] VERBOSE[=<bool>] INCLUDE-SRC[=<bool>]
```

1. Compile all the source files
    ```bash
    make compile
    ```
    > All the source files is located in `src/main/java/` directory.  
    > The generated class files would be in `target/classes/` directory.
2. Packaging and archiving all class files to `jar` file
    ```bash
    make package
    ```
    > Generated `jar` file would be in `target/` directory.
3. Clear all class files (Optional)
    ```bash
    make cleanbin
    ```
    > This option is only clear `target/classes/` recursively.  
    > And does not touch the generated `jar` file neither other directories.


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

    > :bulb: **Tips:**
    > You can do `VERBOSE=` to deactivate it, without using `export` and `value` anymore.  
    > It because you have already export `VERBOSE` variable when you activate it, and `Make`  
    > only checks value of `VERBOSE` variable when it's equivalents to `true`.

#### <a name="include-src_manual" /> Include the Source Files

**Syntax:**  
```bash
make [options] INCLUDE-SRC[=<bool>]
```

The option to include source files while packaging using `make` has been added on [#38](https://github.com/mitsuki31/jmatrix/pull/38).  
It has only 1 way to activate, and doesn't have option to deactivate it.

- Activate

    ```bash
    make [options] INCLUDE-SRC=true
    ```
    > Please note, this option only required by `package` rule, otherwise it just do nothing.  
    > For example:  
    > ```bash
    > make compile package INCLUDE-SRC=true
    > ```

You can also combine the options and rules as long as you want, and as you doesn't put  
the `clean`, `cleanbin`, or `package` rule when the program is uncompiled. For example:  
```bash
make compile package cleanbin check-verbose VERBOSE=true INCLUDE-SRC=true
```

> :warning: **Warning:** For Windows user, it may not works neither on [Powershell][pwsh-wiki] nor [Command Prompt][cmd-wiki], instead try using [Git Bash][git_bash].  
> Default value of all options is `false` (deactivated).

---


### <a name="maven-build" /> Build using Maven

1. Compile all the source files
    ```bash|cmd
    mvn compile
    ```
2. Packaging and archiving all class files to `jar` file
    ```bash|cmd
    mvn package
    ```
3. Install as Maven local repository (Optional)
    ```bash|cmd
    mvn install
    ```

#### <a name="include-src_manual-maven" /> Include the Source Files

You can also include the source files on [Maven][maven] using `include-src` profile.

```bash
mvn package -P include-src
```

### <a name="jar-usage" /> How to Use the JAR File?

It's very simple, the only need to do is:  
- Compile the Program
    ```bash
    javac -cp <jar_file> MyProgram.java
    ```
    > Use `-cp` or `-classpath` switch to tell `javac` to compile the program with specific path to class files or `jar` file.
- Run the Program
    ```bash
    java -cp <jar_file>:. MyProgram
    ```
    > Use colon `:` after `jar` file name to tell `java` to include specific directory when searching for class files.  
    > In the above code, the included directory is `.` *(current directory)*.  
    > :grey_exclamation: **Note:** For Windows use semicolon `;` instead, and enclosed it with double quotes.
    >
    > <p>For example:</p>
    >
    > ```pwsh
    > java -cp "<jar_file>;." MyProgram
    > ```
<br>

Example:
- Create some program
    > For example, the `MyProgram.java` is located in `test/` directory.  
    > But your current directory is in parent directory of `test/` directory, also with the `jar` file.<br>
    > ```
    > .
    > ├── test
    > │     └── MyProgram.java
    > └── jmatrix.jar
    > ```

    ```java
    package test;

    import com.mitsuki.jmatrix.Matrix;

    public class MyProgram
    {
        public static void main(String[] args) {
            double[][] a = { {6, 7}, {1, 9}, {8, 0} };

            Matrix m = new Matrix(a);
            m.display();
        }
    }
    ```

- Compile the program
    ```bash
    javac -cp jmatrix.jar test/MyProgram.java
    ```
- Run the program
    * Linux/Unix
        ```bash
        java -cp jmatrix.jar:test/ MyProgram
        ```

    * Windows
        ```pwsh
        java -cp "jmatrix.jar;test\" MyProgram
        ```

    Or if you have declared `package test;` in `MyProgram.java`.  
    > In code above the `package test;` has been declared, so the correct way is using code below to run the program.
    * Linux/Unix
        ```bash
        java -cp jmatrix.jar:. test.MyProgram
        ```
 
    * Windows
        ```pwsh
        java -cp "jmatrix.jar;." test.MyProgram
        ```
    <br>
    
    The program would print this output:
    ```
    [   [6.0, 7.0]
        [1.0, 9.0]
        [8.0, 0.0]   ]
    ```

---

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

