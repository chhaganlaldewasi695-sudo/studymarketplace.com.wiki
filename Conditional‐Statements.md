<html><body>
<!--StartFragment--><h1><span>Conditional Statements in C</span></h1><h2><span>1. Introduction</span></h2><p><span>Conditional statements are used to make decisions in C programming. They execute different blocks of code depending on whether a condition is true or false.</span></p><h2><span>2. Types of Conditional Statements</span></h2><ol start="1"><li><p><span>if Statement</span></p></li><li><p><span>if-else Statement</span></p></li><li><p><span>Nested if Statement</span></p></li><li><p><span>else-if Ladder</span></p></li><li><p><span>switch Statement</span></p></li></ol><h2><span>3. if Statement</span></h2><p><span>The if statement executes a block of code when the given condition is true.</span></p><h3><span>Syntax</span></h3><pre><code><span>if (condition) {
    // Statements
}</span></code></pre><h3><span>Example</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int age = 20;

    if (age &gt;= 18) {
        printf("You are eligible.");
    }

    return 0;
}</span></code></pre><h2><span>4. if-else Statement</span></h2><p><span>The if-else statement executes one block when the condition is true and another block when it is false.</span></p><h3><span>Example</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int number = 7;

    if (number % 2 == 0) {
        printf("Even Number");
    } else {
        printf("Odd Number");
    }

    return 0;
}</span></code></pre><h2><span>5. Nested if Statement</span></h2><p><span>A nested if means using an if statement inside another if statement.</span></p><h3><span>Example</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int age = 20;

    if (age &gt;= 18) {
        if (age &gt;= 21) {
            printf("Age is 21 or above");
        } else {
            printf("Age is between 18 and 20");
        }
    }

    return 0;
}</span></code></pre><h2><span>6. else-if Ladder</span></h2><p><span>An else-if ladder is used to check multiple conditions one by one.</span></p><h3><span>Example</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int marks = 85;

    if (marks &gt;= 90) {
        printf("Grade A+");
    } else if (marks &gt;= 75) {
        printf("Grade A");
    } else if (marks &gt;= 60) {
        printf("Grade B");
    } else if (marks &gt;= 40) {
        printf("Grade C");
    } else {
        printf("Fail");
    }

    return 0;
}</span></code></pre><h2><span>7. switch Statement</span></h2><p><span>The switch statement is used to select one block of code from multiple choices.</span></p><h3><span>Syntax</span></h3><pre><code><span>switch (expression) {
    case 1:
        // Statements
        break;

    case 2:
        // Statements
        break;

    default:
        // Default statements
}</span></code></pre><h3><span>Example</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int choice = 2;

    switch (choice) {
        case 1:
            printf("Monday");
            break;

        case 2:
            printf("Tuesday");
            break;

        case 3:
            printf("Wednesday");
            break;

        default:
            printf("Invalid Choice");
    }

    return 0;
}</span></code></pre><h2><span>8. Conditional Operator (Ternary Operator)</span></h2><p><span>The ternary operator is a short form of if-else.</span></p><h3><span>Syntax</span></h3><pre><code><span>condition ? expression1 : expression2;</span></code></pre><h3><span>Example</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    int a = 10, b = 20;

    int largest = (a &gt; b) ? a : b;

    printf("Largest = %d", largest);

    return 0;
}</span></code></pre><h2><span>9. Important Operators Used in Conditions</span></h2>
Operator | Meaning
-- | --
== | Equal to
!= | Not equal to
> | Greater than
< | Less than
>= | Greater than or equal to
<= | Less than or equal to
&& | Logical AND
  |   |   | Logical OR
! | Logical NOT

<h2><span>10. Important Points</span></h2><ul><li><p><span>if checks a condition.</span></p></li><li><p><span>if-else provides two possible paths.</span></p></li><li><p><span>Nested if checks conditions inside other conditions.</span></p></li><li><p><span>else-if ladder checks multiple conditions.</span></p></li><li><p><span>switch selects a case based on an expression.</span></p></li><li><p><span>break prevents execution from continuing into the next switch case.</span></p></li><li><p><span>default executes when no case matches.</span></p></li></ul><!--EndFragment-->
</body>
</html>