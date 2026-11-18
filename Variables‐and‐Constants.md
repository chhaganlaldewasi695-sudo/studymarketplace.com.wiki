<html><body>
<!--StartFragment--><h1><span>Variables and Constants in C</span></h1><h2><span>1. Introduction</span></h2><p><span>Variables and constants are important concepts in C programming. They are used to store data in a program.</span></p><h2><span>2. What is a Variable?</span></h2><p><span>A variable is a named memory location used to store data. Its value can change during program execution.</span></p><h3><span>Syntax</span></h3><pre><code><span>data_type variable_name;</span></code></pre><h3><span>Example</span></h3><pre><code><span>int age = 20;
float marks = 85.5;
char grade = 'A';</span></code></pre><h2><span>3. Rules for Naming Variables</span></h2><ol start="1"><li><p><span>A variable name must start with a letter or underscore.</span></p></li><li><p><span>It cannot start with a number.</span></p></li><li><p><span>Spaces are not allowed.</span></p></li><li><p><span>C keywords cannot be used as variable names.</span></p></li><li><p><span>Variable names are case-sensitive.</span></p></li></ol><h2><span>4. Types of Variables</span></h2><ul><li><p><span>Local Variable</span></p></li><li><p><span>Global Variable</span></p></li><li><p><span>Static Variable</span></p></li><li><p><span>Automatic Variable</span></p></li><li><p><span>External Variable</span></p></li><li><p><span>Register Variable</span></p></li></ul><h2><span>5. What is a Constant?</span></h2><p><span>A constant is a fixed value that does not change during program execution.</span></p><h3><span>Using const Keyword</span></h3><pre><code><span>const int MAX = 100;</span></code></pre><h3><span>Using #define</span></h3><pre><code><span>#define PI 3.14159</span></code></pre><h2><span>6. Example Program</span></h2><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int age = 18;
    const float PI = 3.14;

    printf("Age = %d\n", age);
    printf("PI = %.2f", PI);

    return 0;
}</span></code></pre><h2><span>7. Output</span></h2><pre><code><span>Age = 18
PI = 3.14</span></code></pre><h2><span>8. Difference Between Variable and Constant</span></h2>
Variable | Constant
-- | --
Value can change | Value is fixed
Declared using data types | Can use const or #define
Example: int a = 10; | Example: const int a = 10;

<h2><span>9. Important Points</span></h2><ul><li><p><span>Variables store data.</span></p></li><li><p><span>Constants represent fixed values.</span></p></li><li><p><span>Every variable must have a data type.</span></p></li><li><p><span>Use meaningful variable names.</span></p></li><li><p><span>const helps prevent accidental modification.</span></p></li></ul><!--EndFragment-->
</body>
</html>