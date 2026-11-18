<html><body>
<!--StartFragment--><h1><span>Data Types in C Programming</span></h1><h2><span>1. Introduction</span></h2><p><span>Data types define the type of data that a variable can store in C programming.</span></p><p><span>For example, integers, decimal numbers and characters.</span></p><h2><span>2. Types of Data Types in C</span></h2><p><span>C data types are divided into four main categories:</span></p><ol start="1"><li><p><span>Basic Data Types</span></p></li><li><p><span>Derived Data Types</span></p></li><li><p><span>User-Defined Data Types</span></p></li><li><p><span>Void Data Type</span></p></li></ol><h2><span>3. Basic Data Types</span></h2>
Data Type | Description | Example
-- | -- | --
int | Stores integers | int age = 20;
char | Stores characters | char grade = 'A';
float | Stores decimal numbers | float price = 10.5;
double | Stores large precision decimal values | double pi = 3.14159;

<h2><span>4. Derived Data Types</span></h2><p><span>Derived data types are created using basic data types.</span></p><ul><li><p><span>Arrays</span></p></li><li><p><span>Pointers</span></p></li><li><p><span>Functions</span></p></li></ul><p><span>Example:</span></p><pre><code><span>int numbers[5];
int *ptr;</span></code></pre><h2><span>5. User-Defined Data Types</span></h2><p><span>These data types are created by programmers.</span></p><ul><li><p><span>Structure (struct)</span></p></li><li><p><span>Union (union)</span></p></li><li><p><span>Enumeration (enum)</span></p></li><li><p><span>Typedef (typedef)</span></p></li></ul><p><span>Example:</span></p><pre><code><span>struct Student {
    int roll;
    char grade;
};</span></code></pre><h2><span>6. Void Data Type</span></h2><p><span>The void data type represents the absence of a value.</span></p><p><span>Example:</span></p><pre><code><span>void display() {
    printf("Hello");
}</span></code></pre><h2><span>7. Type Modifiers</span></h2><p><span>Type modifiers change the range or properties of basic data types.</span></p><ul><li><p><span>short</span></p></li><li><p><span>long</span></p></li><li><p><span>signed</span></p></li><li><p><span>unsigned</span></p></li></ul><p><span>Example:</span></p><pre><code><span>unsigned int age = 20;
long int population = 100000;</span></code></pre><h2><span>8. Example Program</span></h2><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int age = 18;
    float marks = 85.5;
    char grade = 'A';
    double pi = 3.141592;

    printf("Age = %d\n", age);
    printf("Marks = %.2f\n", marks);
    printf("Grade = %c\n", grade);
    printf("Pi = %lf\n", pi);

    return 0;
}</span></code></pre><h2><span>9. Output</span></h2><pre><code><span>Age = 18
Marks = 85.50
Grade = A
Pi = 3.141592</span></code></pre><h2><span>10. Important Points</span></h2><ul><li><p><span>Data types define the kind of data stored in variables.</span></p></li><li><p><span>int stores integer values.</span></p></li><li><p><span>float and double store decimal values.</span></p></li><li><p><span>char stores character values.</span></p></li><li><p><span>sizeof() operator determines the size of a data type in bytes.</span></p></li><li><p><span>Data type sizes can vary depending on the compiler and system.</span></p></li></ul><!--EndFragment-->
</body>
</html>