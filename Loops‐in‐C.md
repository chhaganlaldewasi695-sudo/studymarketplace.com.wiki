<html><body>
<!--StartFragment--><h1><span>Loops in C Programming</span></h1><h2><span>1. Introduction</span></h2><p><span>Loops in C are used to execute a block of code repeatedly until a given condition becomes false.</span></p><p><span>Loops help reduce code repetition and make programs shorter and easier to understand.</span></p><h2><span>2. Types of Loops in C</span></h2><p><span>There are three main types of loops:</span></p><ol start="1"><li><p><span>for Loop</span></p></li><li><p><span>while Loop</span></p></li><li><p><span>do-while Loop</span></p></li></ol><h2><span>3. for Loop</span></h2><p><span>The for loop is used when we know how many times we want to execute a block of code.</span></p><h3><span>Syntax</span></h3><pre><code><span>for (initialization; condition; increment/decrement) {
    // Statements
}</span></code></pre><h3><span>Example Program</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int i;

    for (i = 1; i &lt;= 5; i++) {
        printf("%d\n", i);
    }

    return 0;
}</span></code></pre><h3><span>Output</span></h3><pre><code><span>1
2
3
4
5</span></code></pre><h2><span>4. while Loop</span></h2><p><span>The while loop executes a block of code as long as the given condition is true.</span></p><h3><span>Syntax</span></h3><pre><code><span>while (condition) {
    // Statements
    // Update
}</span></code></pre><h3><span>Example Program</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int i = 1;

    while (i &lt;= 5) {
        printf("%d\n", i);
        i++;
    }

    return 0;
}</span></code></pre><h3><span>Output</span></h3><pre><code><span>1
2
3
4
5</span></code></pre><h2><span>5. do-while Loop</span></h2><p><span>The do-while loop executes the code at least once before checking the condition.</span></p><h3><span>Syntax</span></h3><pre><code><span>do {
    // Statements
} while (condition);</span></code></pre><h3><span>Example Program</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int i = 1;

    do {
        printf("%d\n", i);
        i++;
    } while (i &lt;= 5);

    return 0;
}</span></code></pre><h3><span>Output</span></h3><pre><code><span>1
2
3
4
5</span></code></pre><h2><span>6. Nested Loops</span></h2><p><span>A loop inside another loop is called a nested loop.</span></p><h3><span>Example Program</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int i, j;

    for (i = 1; i &lt;= 3; i++) {
        for (j = 1; j &lt;= 3; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}</span></code></pre><h3><span>Output</span></h3><pre><code><span>* * *
* * *
* * *</span></code></pre><h2><span>7. Loop Control Statements</span></h2><h3><span>1. break Statement</span></h3><p><span>The break statement immediately terminates the loop.</span></p><pre><code><span>for (int i = 1; i &lt;= 5; i++) {
    if (i == 3) {
        break;
    }
    printf("%d ", i);
}</span></code></pre><p><span>Output:</span></p><pre><code><span>1 2</span></code></pre><h3><span>2. continue Statement</span></h3><p><span>The continue statement skips the current iteration and moves to the next iteration.</span></p><pre><code><span>for (int i = 1; i &lt;= 5; i++) {
    if (i == 3) {
        continue;
    }
    printf("%d ", i);
}</span></code></pre><p><span>Output:</span></p><pre><code><span>1 2 4 5</span></code></pre><h2><span>8. Difference Between Loops</span></h2>
for Loop | while Loop | do-while Loop
-- | -- | --
Entry-controlled | Entry-controlled | Exit-controlled
Initialization, condition and update are in the header | Condition is in the header | Condition is checked after the body
Suitable when iterations are known | Suitable when iterations are not known | Executes at least once

<h2><span>9. Important Loop Programs</span></h2><ol start="1"><li><p><span>Print numbers from 1 to 100.</span></p></li><li><p><span>Print even numbers from 1 to 100.</span></p></li><li><p><span>Print odd numbers from 1 to 100.</span></p></li><li><p><span>Find the sum of first N natural numbers.</span></p></li><li><p><span>Find the factorial of a number.</span></p></li><li><p><span>Print the multiplication table.</span></p></li><li><p><span>Reverse a number.</span></p></li><li><p><span>Check whether a number is prime.</span></p></li><li><p><span>Check whether a number is a palindrome.</span></p></li><li><p><span>Print star patterns.</span></p></li></ol><h2><span>10. Important Points</span></h2><ul><li><p><span>Loops are used for repetition.</span></p></li><li><p><span>C has three main loops.</span></p></li><li><p><span>A loop can be nested inside another loop.</span></p></li><li><p><span>break terminates a loop.</span></p></li><li><p><span>continue skips the current iteration.</span></p></li><li><p><span>An incorrect loop condition can cause an infinite loop.</span></p></li></ul><!--EndFragment-->
</body>
</html>