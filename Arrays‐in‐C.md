# Arrays in C Programming

## 1. Introduction

An array is a collection of elements of the same data type stored in continuous memory locations.

Arrays allow us to store multiple values using a single variable name.

## 2. Types of Arrays in C

1. One-Dimensional Array (1D Array)
2. Two-Dimensional Array (2D Array)
3. Multidimensional Array

## 3. One-Dimensional Array

A one-dimensional array stores elements in a single row or list.

### Syntax

```c
data_type array_name[size];
```

### Example

```c
int numbers[5] = {10, 20, 30, 40, 50};
```

### Example Program

```c
#include <stdio.h>

int main() {
    int numbers[5] = {10, 20, 30, 40, 50};
    int i;

    for (i = 0; i < 5; i++) {
        printf("%d\n", numbers[i]);
    }

    return 0;
}
```

### Output

```text
10
20
30
40
50
```

## 4. Two-Dimensional Array

A two-dimensional array stores data in rows and columns, like a table or matrix.

### Syntax

```c
data_type array_name[rows][columns];
```

### Example

```c
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

### Example Program

```c
#include <stdio.h>

int main() {
    int a[2][3] = {
        {1, 2, 3},
        {4, 5, 6}
    };

    int i, j;

    for (i = 0; i < 2; i++) {
        for (j = 0; j < 3; j++) {
            printf("%d ", a[i][j]);
        }
        printf("\n");
    }

    return 0;
}
```

### Output

```text
1 2 3
4 5 6
```

## 5. Array Indexing

Array indexing is used to access individual elements.

- The first index is 0.
- The second index is 1.
- The last index is size - 1.

Example:

```c
int a[3] = {10, 20, 30};

printf("%d", a[0]);
```

Output:

```text
10
```

## 6. Taking Array Input from User

```c
#include <stdio.h>

int main() {
    int a[5], i;

    printf("Enter 5 numbers:\n");

    for (i = 0; i < 5; i++) {
        scanf("%d", &a[i]);
    }

    printf("Array elements are:\n");

    for (i = 0; i < 5; i++) {
        printf("%d ", a[i]);
    }

    return 0;
}
```

## 7. Important Array Programs

1. Print array elements.
2. Find the sum of array elements.
3. Find the average of array elements.
4. Find the largest element.
5. Find the smallest element.
6. Reverse an array.
7. Search an element in an array.
8. Sort array elements.
9. Add two matrices.
10. Find the transpose of a matrix.

## 8. Advantages of Arrays

- Store multiple values using one variable name.
- Easy access using index numbers.
- Useful for sorting and searching.
- Reduce the need for multiple variables.

## 9. Limitations of Arrays

- Array size is fixed after declaration.
- All elements have the same data type.
- Accessing an invalid index causes undefined behavior.

## 10. Important Points

- Array indexing starts from 0.
- Arrays store elements of the same data type.
- Array elements are stored in contiguous memory locations.
- Use loops to access array elements.
- Always keep array indexes within valid bounds.