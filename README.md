# Java Basic Loop Template

This project is a simple Java application demonstrating the *Instance Main Method* syntax (introduced in Java 21). It prints a welcome message and iterates through a loop to display numbers.

## 📝 Description

The program serves as a basic starting point for Java development. It performs two primary functions:
1.  Prints a formatted "Hello and welcome!" string.
2.  Executes a for loop 5 times, printing the current iteration count (i = 1 to i = 5).

## ⚠ Important: Java Version Requirement

This code uses *Implicitly Declared Classes* (no public class Main wrapper) and *Instance Main Methods* (void main()).

* *Required JDK:* Java 21 or higher.
* *Preview Features:* Depending on your exact Java version, you may need to enable preview features to run this syntax.

## ⚙ Dependencies

**Note on IO.println**: 
The code uses IO.println instead of the standard System.out.println. 
* If you have a custom IO class in your package, ensure it is compiled.
* If you do not have a custom IO class, you must replace IO.println with System.out.println for the code to compile.

## 🚀 How to Run

### Using IntelliJ IDEA (Recommended)
1.  Open the project in *IntelliJ IDEA*.
2.  Ensure your *Project SDK* is set to Java 21+.
3.  Click the green *Run* icon <img src="https://resources.jetbrains.com/help/img/idea/2024.1/icons.actions.execute.svg" width="16"/> in the gutter next to void main().

### Using Command Line
If you have JDK 21+ installed and the IO helper class is available:

```bash
# Compile (if using preview features in Java 21)
javac --release 21 --enable-preview Main.java

# Run
java --enable-preview Main
