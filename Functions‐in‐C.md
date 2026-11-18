# Functions in C Programming

## 1. Introduction

A function in C is a block of code that performs a specific task.

Functions help divide a large program into smaller and manageable parts.

## 2. Advantages of Functions

- Code reusability
- Easy debugging
- Better readability
- Reduces code repetition
- Makes programs modular

## 3. Types of Functions

There are two main types of functions in C:

1. Library Functions
2. User-Defined Functions

### Library Functions

These are predefined functions provided by C libraries.

Examples:
- printf()
- scanf()
- strlen()
- sqrt()
- strcpy()

### User-Defined Functions

These are functions created by programmers according to their requirements.

## 4. Function Declaration

A function declaration tells the compiler about the function name, return type and parameters.

Example:

```c
int add(int, int);
```

## 5. Function Definition

A function definition contains the actual code that performs the task.

Example:

```c
int add(int a, int b) {
    return a + b;
}
```

## 6. Function Calling

A function call executes the function.

Example:

```c
result = add(10, 20);
```

## 7. Basic Function Program

```c
#include <stdio.h>

int add(int a, int b);

int main() {
    int result;

    result = add(10, 20);

    printf("Sum = %d", result);

    return 0;
}

int add(int a, int b) {
    return a + b;
}
```

### Output

```text
Sum = 30
```

## 8. Four Categories of User-Defined Functions

### 1. No Arguments and No Return Value

```c
void display() {
    printf("Hello World");
}
```

### 2. Arguments and No Return Value

```c
void add(int a, int b) {
    printf("Sum = %d", a + b);
}
```

### 3. No Arguments but Return Value

```c
int getNumber() {
    return 10;
}
```

### 4. Arguments and Return Value

```c
int multiply(int a, int b) {
    return a * b;
}
```

## 9. Recursion in C

Recursion is a process in which a function calls itself.

### Example Program

```c
#include <stdio.h>

int factorial(int n) {
    if (n == 0 || n == 1) {
        return 1;
    }

    return n * factorial(n - 1);
}

int main() {
    printf("Factorial = %d", factorial(5));

    return 0;
}
```

### Output

```text
Factorial = 120
```

## 10. Local and Global Variables

### Local Variable
A variable declared inside a function or block is called a local variable.

### Global Variable
A variable declared outside all functions is called a global variable.

## 11. Important Function Programs

1. Addition using function.
2. Subtraction using function.
3. Multiplication using function.
4. Find factorial using function.
5. Check even or odd using function.
6. Find the largest of two numbers.
7. Check prime number using function.
8. Find the sum of array elements using function.
9. Swap two numbers using function.
10. Calculate power using function.

## 12. Important Points

- Functions divide programs into smaller parts.
- Every function has a name.
- A function can accept parameters.
- A function may return a value.
- void means no return value.
- Recursion means a function calling itself.
- A function prototype declares a function before its use.