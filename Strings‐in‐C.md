<html><body>
<!--StartFragment--><h1><span>Strings in C Programming</span></h1><h2><span>1. Introduction</span></h2><p><span>A string in C is a sequence of characters terminated by a special null character (</span><code><span>\0</span></code><span>).</span></p><p><span>Strings are used to store names, words, sentences and other text.</span></p><h2><span>2. String Declaration</span></h2><h3><span>Syntax</span></h3><pre><code><span>char string_name[size];</span></code></pre><h3><span>Example</span></h3><pre><code><span>char name[20] = "Rahul";</span></code></pre><h2><span>3. String Initialization</span></h2><p><span>A string can be initialized in two ways.</span></p><h3><span>Method 1</span></h3><pre><code><span>char name[10] = "Hello";</span></code></pre><h3><span>Method 2</span></h3><pre><code><span>char name[] = {'H', 'e', 'l', 'l', 'o', '\0'};</span></code></pre><h2><span>4. Taking String Input</span></h2><h3><span>Using scanf()</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    char name[30];

    printf("Enter your name: ");
    scanf("%29s", name);

    printf("Your name is %s", name);

    return 0;
}</span></code></pre><p><span>Note: scanf() with %s reads only up to the first whitespace.</span></p><h3><span>Using fgets()</span></h3><pre><code><span>#include &lt;stdio.h&gt;

int main() {
    char name[50];

    printf("Enter your full name: ");
    fgets(name, sizeof(name), stdin);

    printf("Your name is %s", name);

    return 0;
}</span></code></pre><h2><span>5. String Handling Functions</span></h2><p><span>String handling functions are available in the </span><code><span>string.h</span></code><span> header file.</span></p>
Function | Description
-- | --
strlen() | Finds string length
strcpy() | Copies one string into another
strcat() | Joins two strings
strcmp() | Compares two strings

<h2><span>10. Important Points</span></h2><ul><li><p><span>Strings are character arrays in C.</span></p></li><li><p><span>Every C string ends with </span><code><span>\0</span></code><span>.</span></p></li><li><p><span>String functions are declared in </span><code><span>string.h</span></code><span>.</span></p></li><li><p><span>Array size must be sufficient for all characters and the null terminator.</span></p></li><li><p><span>Use fgets() to read a line containing spaces.</span></p></li><li><p><span>Always avoid writing beyond the allocated string array.</span></p></li></ul><!--EndFragment-->
</body>
</html>