# Structure of a C Program

## Introduction
The structure of a C program defines how a C program is organized. Every C program follows a basic structure.

## Basic Structure of C Program

```c
#include <stdio.h>

int main() {

    // Declaration Section
    int a = 10;
    int b = 20;

    // Execution Section
    printf("Sum = %d", a + b);

    return 0;
}
```

## Main Parts of C Program

### 1. Documentation Section
This section contains comments that describe the program.

Example:
```c
// This is a simple C program
```

### 2. Preprocessor Section
It includes header files using #include.

Example:
```c
#include <stdio.h>
```

### 3. Main Function
The main() function is the starting point of program execution.

Example:
```c
int main()
```

### 4. Declaration Section
Variables are declared in this section.

Example:
```c
int a, b;
```

### 5. Execution Section
This section contains statements that perform operations.

Example:
```c
printf("Hello World");
```

### 6. Return Statement
The return statement ends the main function and returns a status value.

Example:
```c
return 0;
```

## Output

```text
Sum = 30
```

## Important Points
- Every C program must have a main() function.
- Header files provide library functions.
- Statements generally end with a semicolon (;).
- Curly braces {} define a block of code.
- C is a case-sensitive language.