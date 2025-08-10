# AWK_PROGRAMMING_TUTORIAL
Awk Programming Zero to Mastery Tutorial by - Dibakash Baruah
Author: Dibakash Baruah, Digiattract.com, IIT Madras BS Degree Student. 


# Awk: A Zero to Mastery Tutorial

## What is Awk?

Awk is a programming language designed for processing text files. Its name comes from the initials of its developers: Alfred Aho, Peter Weinberger, and Brian Kernighan. It's often referred to as a "report-making language" because it's excellent at extracting, transforming, and formatting data.

**Key Characteristics:**

*   **Pattern-Action Language:** Awk scripts consist of `pattern { action }` pairs. If a line matches the `pattern`, the `action` is performed on that line.
*   **Record-Oriented:** It processes text files line by line (each line is a "record").
*   **Field-Oriented:** Each line is automatically split into "fields" (words or columns).
*   **Interpreted Language:** You don't compile Awk code; it's executed directly.
*   **Powerful for Data Manipulation:** Excellent for filtering, reformatting, calculating sums/averages, and generating reports from structured text data (like CSV, log files, etc.).

## Why use Awk? (Awk vs. Grep vs. Sed)

*   **`grep`**: Finds lines that match a pattern. Great for simple filtering.
    *   *Example:* `grep "error" logfile.txt` (finds lines containing "error")
*   **`sed`**: Streams editor. Excellent for simple text transformations (replacing, deleting lines).
    *   *Example:* `sed 's/old/new/g' file.txt` (replaces all "old" with "new")
*   **`awk`**: Best when you need to:
    *   Process data based on *fields* (columns).
    *   Perform calculations (sums, averages).
    *   Generate formatted reports.
    *   Apply complex logic (if/else, loops).
    *   Maintain state across lines (e.g., count lines, sum values).

Think of it as: `grep` for "which lines?", `sed` for "change lines", `awk` for "what's in the lines, and what can I do with it?".

## Basic Structure: `pattern { action }`

Awk reads input one line at a time. For each line, it checks if it matches the `pattern`. If it does, it executes the `action` block for that line. If no `pattern` is given, the `action` is executed for *every* line. If no `action` is given, the default action is `print $0` (print the entire line).

```bash
awk 'pattern { action }' input_file
```

---

### Part 1: The Absolute Basics - Your First Awk Commands

Let's create a sample file to work with.
`data.txt`:
```
Alice 25 NewYork
Bob 30 London
Charlie 22 Paris
David 35 NewYork
Eve 28 London
```

#### 1. Printing Every Line (Default Behavior)

If you don't provide a pattern or an action, Awk's default action is `print $0` (print the entire line).

```bash
awk '1' data.txt
# OR
awk '{print}' data.txt
# OR
awk '{print $0}' data.txt
```
**Output:**
```
Alice 25 NewYork
Bob 30 London
Charlie 22 Paris
David 35 NewYork
Eve 28 London
```
*   `'1'` is a pattern that is always true (non-zero), so the default action (print the line) is performed for every line.

#### 2. Fields: `$1, $2, $3, ...` and `$0`

Awk automatically splits each line into fields based on a default field separator (any whitespace: spaces, tabs).

*   `$0`: Represents the entire line.
*   `$1`: The first field.
*   `$2`: The second field.
*   `$N`: The Nth field.

Let's print specific fields:

```bash
awk '{print $1}' data.txt      # Prints the first field (Name)
# Output:
# Alice
# Bob
# Charlie
# David
# Eve

awk '{print $1, $3}' data.txt  # Prints the first and third fields, separated by a space (default OFS)
# Output:
# Alice NewYork
# Bob London
# Charlie Paris
# David NewYork
# Eve London

awk '{print "Name:", $1, "Age:", $2}' data.txt # Prints custom text along with fields
# Output:
# Name: Alice Age: 25
# Name: Bob Age: 30
# Name: Charlie Age: 22
# Name: David Age: 35
# Name: Eve Age: 28
```

#### 3. Field Separator (`FS`)

By default, `FS` (Field Separator) is any whitespace. You can change it using the `-F` option or by setting the `FS` variable.

Let's imagine `data_comma.txt`:
```
Alice,25,NewYork
Bob,30,London
Charlie,22,Paris
```

```bash
awk -F',' '{print $1, $2, $3}' data_comma.txt # Use -F to set comma as separator
# Output:
# Alice 25 NewYork
# Bob 30 London
# Charlie 22 Paris
```

#### 4. Output Field Separator (`OFS`)

`OFS` (Output Field Separator) is the string used to separate fields when you use a comma in `print`. By default, it's a single space.

```bash
awk -F',' 'BEGIN {OFS=" -- "} {print $1, $2, $3}' data_comma.txt
# Output:
# Alice -- 25 -- NewYork
# Bob -- 30 -- London
# Charlie -- 22 -- Paris
```
*   `BEGIN { ... }`: This is a special `pattern` that executes its action *before* any input lines are read. We'll cover it more later. Here, it sets `OFS` for the entire script.

---

### Part 2: Patterns - Filtering and Logic

Patterns control *when* an action is executed.

#### 1. Regular Expression Patterns

You can use regular expressions (regex) to match lines. The regex is enclosed in slashes `/regex/`.

```bash
awk '/NewYork/ {print $1, $3}' data.txt # Prints name and city for people from NewYork
# Output:
# Alice NewYork
# David NewYork

awk '$1 ~ /o/ {print $1}' data.txt      # Prints names where the first field contains 'o'
# Output:
# Bob
# Charlie
# London
# Eve
# Explanation: `~` checks if a field matches a regex. `!~` checks if it does NOT match.

awk '!/London/ {print $0}' data.txt    # Prints lines NOT containing "London"
# Output:
# Alice 25 NewYork
# Charlie 22 Paris
# David 35 NewYork
```

#### 2. Relational Expressions (Comparison Patterns)

You can use comparison operators (`==`, `!=`, `<`, `<=`, `>`, `>=`) to compare fields or variables.

```bash
awk '$2 > 28 {print $1, $2}' data.txt # Prints name and age for people older than 28
# Output:
# Bob 30
# David 35

awk '$3 == "London" {print $1}' data.txt # Prints name for people from London
# Output:
# Bob
# Eve

awk '$1 == "Alice" || $1 == "Charlie" {print $1, $2}' data.txt # Logical OR
# Output:
# Alice 25
# Charlie 22

awk '$2 > 20 && $3 == "NewYork" {print $1}' data.txt # Logical AND
# Output:
# Alice
# David
```

#### 3. Range Patterns

A range pattern matches from the first line that satisfies `pattern1` until the first line that satisfies `pattern2` (inclusive).

```bash
# Let's use a slightly larger file for range: numbers.txt
# 1
# 2
# 3
# 4
# 5
# 6
# 7
# 8
# 9
# 10

awk '/3/, /7/ {print}' numbers.txt
# Output:
# 3
# 4
# 5
# 6
# 7
```

#### 4. Special Patterns: `BEGIN` and `END`

*   `BEGIN { action }`: The action is executed *once* before any input lines are read. Useful for setting variables, printing headers, etc.
*   `END { action }`: The action is executed *once* after all input lines have been read. Useful for printing summaries, totals, etc.

```bash
awk 'BEGIN {print "--- Report Start ---"} {print $1} END {print "--- Report End ---"}' data.txt
# Output:
# --- Report Start ---
# Alice
# Bob
# Charlie
# David
# Eve
# --- Report End ---
```

---

### Part 3: Built-in Variables and User-Defined Variables

Awk provides several useful built-in variables, and you can define your own.

#### 1. Built-in Variables

| Variable | Description                                    |
| :------- | :--------------------------------------------- |
| `NR`     | Number of the current record (line number).    |
| `NF`     | Number of fields in the current record.        |
| `FS`     | Field Separator (default: whitespace).         |
| `OFS`    | Output Field Separator (default: space).       |
| `RS`     | Record Separator (default: newline).           |
| `ORS`    | Output Record Separator (default: newline).    |
| `FILENAME` | Name of the current input file.              |
| `ARGC`   | Number of command-line arguments.              |
| `ARGV`   | Array of command-line arguments.               |

**Examples:**

```bash
awk '{print NR, $0}' data.txt # Print line number and the line itself
# Output:
# 1 Alice 25 NewYork
# 2 Bob 30 London
# 3 Charlie 22 Paris
# 4 David 35 NewYork
# 5 Eve 28 London

awk '{print NF, $0}' data.txt # Print number of fields and the line
# Output:
# 3 Alice 25 NewYork
# 3 Bob 30 London
# 3 Charlie 22 Paris
# 3 David 35 NewYork
# 3 Eve 28 London

awk 'NR == 2 {print $0}' data.txt # Print only the 2nd line
# Output:
# Bob 30 London

awk '$NF == "NewYork" {print $1}' data.txt # $NF refers to the last field
# Output:
# Alice
# David
```

#### 2. User-Defined Variables

You can create your own variables. They don't need to be declared; they are initialized to `0` or `""` (empty string) automatically.

```bash
awk '{ sum_age += $2 } END {print "Total age:", sum_age}' data.txt
# Output:
# Total age: 140
# Explanation: `sum_age += $2` is shorthand for `sum_age = sum_age + $2`.

awk 'BEGIN { count = 0 } /London/ { count++ } END {print "People from London:", count}' data.txt
# Output:
# People from London: 2
```

**Passing Variables from the Command Line:**

Use the `-v` option to set Awk variables from the shell.

```bash
awk -v my_city="NewYork" '$3 == my_city {print $1}' data.txt
# Output:
# Alice
# David
```
*   This is very useful for making your Awk scripts more flexible.

---

### Part 4: Control Flow Statements

Awk supports standard programming constructs like `if/else`, `for` loops, and `while` loops.

#### 1. `if`, `else if`, `else`

```bash
awk '{
    if ($2 < 25) {
        print $1, "is young."
    } else if ($2 >= 25 && $2 < 35) {
        print $1, "is middle-aged."
    } else {
        print $1, "is older."
    }
}' data.txt
# Output:
# Charlie is young.
# Alice is middle-aged.
# Bob is middle-aged.
# David is older.
# Eve is middle-aged.
```

#### 2. `for` Loops

Awk has two types of `for` loops:

*   **C-style numeric for loop:**
    ```awk
    BEGIN {
        for (i = 1; i <= 5; i++) {
            print "Number:", i
        }
    }
    ```
    **Output:**
    ```
    Number: 1
    Number: 2
    Number: 3
    Number: 4
    Number: 5
    ```

*   **`for (variable in array)` loop (for associative arrays - covered later):**

#### 3. `while` Loops

```awk
# Example to print numbers 1 to 5
BEGIN {
    i = 1
    while (i <= 5) {
        print "Count:", i
        i++
    }
}
```
**Output:**
```
Count: 1
Count: 2
Count: 3
Count: 4
Count: 5
```

#### 4. `break`, `continue`, `next`, `exit`

*   `break`: Exits the current loop.
*   `continue`: Skips the rest of the current loop iteration and goes to the next.
*   `next`: Skips the rest of the *current record's action block* and immediately reads the next input line.
*   `exit`: Exits the Awk script completely.

```bash
awk '{
    if ($2 < 25) {
        print $1, "too young to process fully. Skipping to next line."
        next # Skips the rest of the action block for this line
    }
    # This part will only be executed if age is 25 or more
    ^Tprint $1, $2, $3, "Processed."
    if (NR == 4) {
        print "Reached 4th record. Exiting."
        exit # Stops the Awk script immediately
    }
}' data.txt
# Output:
# Charlie too young to process fully. Skipping to next line.
# Alice 25 NewYork Processed.
# Bob 30 London Processed.
# David 35 NewYork Processed.
# Reached 4th record. Exiting.
```

---

### Part 5: Built-in Functions

Awk provides a rich set of built-in functions for strings, numbers, and I/O.

#### 1. String Functions

*   `length(string)`: Returns the length of a string.
*   `substr(string, start, length)`: Returns a substring.
*   `index(string, substring)`: Returns the position of the first occurrence of `substring` in `string`.
*   `match(string, regex)`: Returns the starting position of the first match of `regex` in `string`. Sets `RSTART` and `RLENGTH`.
*   `sub(regex, replacement, target_string)`: Substitutes the *first* occurrence of `regex` with `replacement` in `target_string`. Returns `1` if substitution made, `0` otherwise. If `target_string` omitted, defaults to `$0`.
*   `gsub(regex, replacement, target_string)`: Substitutes *all* occurrences.
*   `split(string, array, separator)`: Splits `string` into elements of `array` using `separator`. Returns the number of elements.

**Examples:**

```bash
awk '{print $1, length($1)}' data.txt # Print name and its^T length
# Output:
# Alice 5
# Bob 3
# Charlie 7
# David 5
# Eve 3

awk '{print substr($1, 1, 3)}' data.txt # Print first 3 characters of name
# Output:
# Ali
# Bob
# Cha
# Dav
# Eve

awk '{ gsub(/o/,"O",$3); print $3 }' data.txt # Replace all 'o' with 'O' in city name
# Output:
# NewYOrk
# LOndOn
# Paris
# NewYOrk
# LOndOn
```

#### 2. Numeric Functions

*   `int(x)`: Returns the integer part of `x`.
*   `sqrt(x)`: Returns the square root of `x`.
*   `rand()`: Returns a pseudo-random number between 0 and 1.
*   `srand(x)`: Seeds the random number generator (use `srand()` without `x` to seed with time).

```bash
awk 'BEGIN {srand(); print int(rand()*100)}' # Print a random integer between 0-99
# Output: (e.g.) 73
```

#### 3. I/O Functions

*   `getline`: Reads the next record from the current input file (or specified file/pipe).
*   `system(command)`: Executes a shell command.

```bash
awk 'BEGIN { system("echo Hello from Awk!") }'
# Output:
# Hello from Awk!
```

---

### Part 6: Arrays (Associative Arrays)

This is one of Awk's most powerful features! Awk arrays are *associative*, meaning they are indexed by strings (or numbers, which are converted to strings). This is like a dictionary or hash map in other languages.

#### 1. Basic Associative Array Usage

```bash
awk '{
    city_count[$3]++ # Increment count for each city
}
END {
    for (city in city_count) { # Loop through the array
        print city, city_count[city]
    }
}' data.txt
# Output (order may vary due to array traversal):
# NewYork 2
# London 2
# Paris 1
```
*   `city_count[$3]++`: This is elegant. If `$3` (e.g., "NewYork") is not yet an index in `city_count`, it's created and initialized to 0 before being incremented to 1. If it exists, its value is incremented.

#### 2. Checking for Array Membership (`in`)

```bash
awk 'BEGIN {
    colors["red"] = 1
    colors["blue"] = 1
    if ("red" in colors) print "Red is a color!"
    if ("green" in colors) print "Green is a color!"
}'
# Output:
# Red is a color!
```

### 3. Deleting Array Elements (`delete`)

```bash
awk 'BEGIN {
    nums[1] = "one"; nums[2] = "two"; nums[3] = "three"
    print "Before delete:"
    for (i in nums) print i, nums[i]
    delete nums[2]
    print "\nAfter delete:"
    for (i in nums) print i, nums[i]
}'
# Output:
# Before delete:
# 1 one
# 2 two
# 3 three
#
# After delete:
# 1 one
# 3 three
```

---

### Part 7: Input and Output Redirection

Awk can take input from multiple files, pipes, and can direct its output.

#### 1. Input from Multiple Files

```bash
# Assuming data.txt and more_data.txt exist
# more_data.txt:
# Frank 40 Berlin
# Grace 27 NewYork

awk '{print FILENAME, NR, $0}' data.txt more_data.txt
# Output:
# data.txt 1 Alice 25 NewYork
# data.txt 2 Bob 30 London
# data.txt 3 Charlie 22 Paris
# data.txt 4 David 35 NewYork
# data.txt 5 Eve 28 London
# more_data.txt 6 Frank 40 Berlin
# more_data.txt 7 Grace 27 NewYork
```
*   `NR` continues counting across files.
*   `FNR` (File Number of Record) resets for each file.

```bash
awk '{print FILENAME, FNR, $0}' data.txt more_data.txt
# Output:
# data.txt 1 Alice 25 NewYork
# data.txt 2 Bob 30 London
# ...
# more_data.txt 1 Frank 40 Berlin
# more_data.txt 2 Grace 27 NewYork
```

#### 2. Piping Input to Awk

Awk is often used as part of a pipeline.

```bash
ls -l | awk 'NR > 1 {print $9, $5}' # List files, skip header, print name and size
# Output (example, will vary):
# data.txt 100
# data_comma.txt 50
# ...
```

#### 3. Redirecting Output from Awk

You can redirect Awk's `print` output using `>` (overwrite) or `>>` (append).

```bash
awk '$3 == "NewYork" {print $1 > "newyork_people.txt"}' data.txt
# This will create/overwrite 'newyork_people.txt' with:
# Alice
# David
```

#### 4. Output to Pipes

You can pipe Awk's output directly into another command.

```bash
awk '$2 > 28 {print $1}' data.txt | sort
# Output:
# Bob
# David
```

---

### Part 8: Awk Scripting - Beyond the Command Line

For more complex Awk programs, it's better to put the script in a file.

#### 1. Running from a File (`-f`)

Create `my_script.awk`:
```awk
# my_script.awk
BEGIN {
    print "--- Age Report ---"
    print "Name\tAge\tStatus"
    print "------------------"
    total_age = 0
    count = 0
}

{
    total_age += $2
    count++

    if ($2 < 25) {
        status = "Young"
    } else if ($2 >= 25 && $2 < 35) {
        status = "Mid-aged"
    } else {
        status = "Older"
    }
    printf "%-8s\t%-5d\t%s\n", $1, $2, status
}

END {
    if (count > 0) {
        avg_age = total_age / count
        printf "------------------\nAverage age: %.2f\n", avg_age
    } else {
        print "No data processed."
    }
    print "--- Report End ---"
}
```

Now run it:
```bash
awk -f my_script.awk data.txt
```
**Output:**
```
--- Age Report ---
Name    Age     Status
------------------
Alice   25      Mid-aged
Bob     30      Mid-aged
Charlie 22      Young
David   35      Older
Eve     28      Mid-aged
------------------
Average age: 28.00
--- Report End ---
```

#### 2. Making Awk Scripts Executable (Shebang)

You can add a shebang line `#!/usr/bin/awk -f` (or `#!/usr/bin/gawk -f` for GNU Awk) to the top of your script and make it executable.

```bash
# my_script_executable.awk
#!/usr/bin/awk -f

# Rest of the script from my_script.awk
BEGIN {
    print "--- Age Report ---"
    # ... (rest of the script)
}
# ...
```

Make it executable:
```bash
chmod +x my_script_executable.awk
```

Then run it directly:
```bash
./my_script_executable.awk data.txt
```

---

### Part 9: Practical Use Cases / Real-World Scenarios

#### 1. Filtering and Reformatting Log Files

Imagine `access.log`:
```
192.168.1.1 GET /index.html 200 1234
192.168.1.2 POST /login 401 56
192.168.1.1 GET /images/logo.png 200 789
192.168.1.3 GET /data.json 200 450
192.168.1.2 GET /dashboard 200 900
```

**Task:** Find all successful (200 OK) GET requests and print the IP, URL, and size.

```bash
awk '$2 == "GET" && $4 == 200 {print "IP:", $1, "URL:", $3, "Size:", $5}' access.log
# Output:
# IP: 192.168.1.1 URL: /index.html Size: 1234
# IP: 192.168.1.1 URL: /images/logo.png Size: 789
# IP: 192.168.1.3 URL: /data.json Size: 450
# IP: 192.168.1.2 URL: /dashboard Size: 900
```

#### 2. Calculating Sums and Averages

**Task:** Calculate the total age and average age from `data.txt`. (We already did this in `my_script.awk`, but here's a concise version):

```bash
awk '{sum_age += $2; count++} END {print "Total Age:", sum_age, "Average Age:", sum_age/count}' data.txt
# Output:
# Total Age: 140 Average Age: 28
```

#### 3. Generating Unique Counts

**Task:** Count how many people are from each city.

```bash
awk '{city_counts[$3]++} END {for (city in city_counts) print city ": " city_counts[city]}' data.txt
# Output (order may vary):
# NewYork: 2
# London: 2
# Paris: 1
```

#### 4. Transposing Data (Basic Example)

This is more complex, but Awk can do it. Let's say you have:
`transpose_data.txt`:
```
Name: Alice
Age: 25
City: NewYork
---
Name: Bob
Age: 30
City: London
```

**Task:** Turn this into a CSV-like format.

```bash
awk -F': ' '
BEGIN { RS = "---" ; print "Name,Age,City" } # Set record separator, print header
/Name:/ {name=$2}
/Age:/ {age=$2}
/City:/ {city=$2}
{
    # This block executes for every line within a record
    # We only print when a new record is about to start OR at the end
    # (RS is consumed, so we print on the first line of the new record)
    # The trick here is that all fields of a record are processed before RS is re-evaluated.
}
END {
    # After processing all records, print any pending data (last record)
    if (name != "" && age != "" && city != "") {
        printf "%s,%s,%s\n", name, age, city
    }
}
' transpose_data.txt
# The above Awk for transposition can be tricky due to how records are processed.
# A simpler, more robust way for this specific structure:

awk -F': ' '
    BEGIN {
        ORS="" # Do not add newline after print
        print "Name,Age,City\n" # Print header with a newline
    }
    $1 == "Name" { printf "%s,", $2 }
    $1 == "Age" { printf "%s,", $2 }
    $1 == "City" {
        printf "%s", $2;
        if (NR % 3 == 0) printf "\n" # Print newline after every 3 data lines (City)
    }
' transpose_data.txt
# Output:
# Name,Age,City
# Alice,25,NewYork
# Bob,30,London
```
This is a more advanced example. The `ORS=""` and conditional `printf "\n"` are key.

---

### Part 10: GNU Awk (Gawk) Extensions (Briefly)

Most Linux systems use GNU Awk (Gawk) as their default `awk`. Gawk offers some powerful extensions:

*   **`FIELDWIDTHS`**: For fixed-width data.
*   **`nextfile`**: Skips to the next input file.
*   **`ARGIND`**: Index of the current file in `ARGV`.
*   **`asort`, `asorti`**: Functions to sort array elements or indices.
*   **`gensub`**: More powerful substitution than `sub`/`gsub`.
*   **Two-way I/O with pipes (`command | getline` and `print | "command"`)**: Enables more dynamic interaction with external commands.
*   **User-defined functions**: Can be defined using `function name(parameters) { ... }`.

While these are beyond "zero to mastery," be aware they exist when looking at more complex Awk scripts or considering specific advanced tasks.

---

### Tips for Mastery

1.  **Start Simple:** Don't try to write a complex script all at once. Build it up piece by piece.
2.  **Understand `pattern { action }`:** This is the core.
3.  **Master Fields:** `$0`, `$1`, `$NF`, `FS`, `OFS` are fundamental.
4.  **Embrace Associative Arrays:** They are the key to many powerful Awk solutions (counting, grouping, summarizing).
5.  **Use `BEGIN` and `END`:** For setup and summary.
6.  **Practice Regular Expressions:** Awk leverages regex heavily.
7.  **Read and Experiment:** Look at examples online, and try to modify them or write your own for small tasks.
8.  **Use `print` vs `printf`:**
    *   `print` is simpler, adds `OFS` between arguments and `ORS` at the end.
    *   `printf` gives you precise control over formatting (like C's `printf`), no automatic separators or newlines.
9.  **When to Use Awk:** If you need to manipulate structured text column-wise, perform calculations, or generate reports, Awk is usually a fantastic choice. If it's just line matching, `grep`. If it's simple substitutions, `sed`.

---

### Conclusion

Awk is a remarkable tool that combines the power of pattern matching with a full programming language. It excels at tasks that involve processing structured data, making it an indispensable part of the Unix toolkit for system administrators, data analysts, and anyone dealing with text files.

You've now covered:
*   The basic structure of Awk programs.
*   How Awk processes records and fields.
*   Using patterns for filtering (regex, comparisons, ranges).
*   Built-in and user-defined variables.
*   Control flow statements (`if`, `for`, `while`, `next`, `exit`).
*   Built-in functions for string, numeric, and I/O operations.
*   The power of associative arrays.
*   Input/output handling.
*   Writing and executing Awk scripts from files.
*   Practical use cases.
