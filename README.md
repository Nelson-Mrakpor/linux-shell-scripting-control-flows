# linux-shell-scripting-control-flows

This project explores control flow constructs in Linux Shell Scripting.
It demonstrates conditional statements, loops, and practical real-world
use cases such as system monitoring and user input validation. The goal
is to provide beginner-friendly explanations while also showing
automation tasks relevant to DevOps and system administration.

## Control Flow

Control flow statements allow scripts to decide what to do or how to
proceed based on conditions, loops, or user inputs. They are essential
for building automation scripts in Linux.

In Bash and other shell interpreters, there are control flow statements
like:

``` bash
if - else
for loops
while loops
case statements
```

All these are used to control the flow of execution in your scripts.

In simple terms, control flow directs the order in which commands or
instructions are executed in a script.

## Understanding Control Flow

Let us use an example to explore control flow.

1.  Create a script called `control_flow.sh`

2.  Enter the following code:

``` bash
#!/bin/bash

read -p "Enter a number: " num
echo "You have entered the number $num"
```

3.  Execute the script

![First script execution](first-execution.png)

When you execute the script, it prompts you to enter a number. The
`read` command takes the input and stores it in the variable `num`. The
`echo` command then accesses this variable and prints its value on the
screen.

Since we now have something stored in the `num` variable, we can use
control flow to determine what the script executes next.

### if statement

The `if` statement in bash allows you to execute commands based on
conditions. The basic syntax is:

``` bash
if [ condition ]; then
    commands
fi
```

-   `if`: keyword that starts the conditional statement.
-   `[ condition ]`: the condition(s) to evaluate.
-   `then`: if the condition is true, execute the commands that follow
    this keyword.
-   `fi`: ends the if statement block.

Now let's use it in our script. Open the script `control_flow.sh` and
enter the following code:

``` bash
if [ $num -gt 0 ]; then
    echo "The number is positive."
fi
```

Notice the keyword `-gt` (greater than) in the condition. This is an
operator used within the conditional block to perform numerical
comparisons between values.

Execute the script and observe its output.

![Executing the if statement](if-execution.png)

On executing the script, the `read` command takes in the input and
stores it in the variable `num`. The `-gt` operator then compares the
value of the variable with `0`. If the condition is true, the `echo`
command outputs `The number is positive.`.

### elif statement

The `elif` stands for `else if`, allowing you to test additional
conditions if the previous `if` or `elif` conditions were not met. It
helps to add more layers of decision-making to your script.

The basic syntax for `elif` is:

``` bash
if [ condition1 ]; then
    commands1
elif [ condition2 ]; then
    commands2
fi
```

-   `elif`: keyword right after an `if` or another `elif` block. It
    allows you to specify an alternative condition to test if the
    previous conditions were false.
-   `[ condition2 ]`: the new condition to evaluate, only evaluated if
    the preceding condition is false.

Now let's apply the `elif` to our script. Open the script
`control_flow.sh` and enter the following:

``` bash
elif [ $num -lt 0 ]; then
    echo "The number is negative."
fi
```

`-lt`: This is the less than operator that checks if the number is less
than 0.

Run the script and enter a number less than 0 when prompted.

![Executing the elif statement](elif-execution.png)

As can be seen from the output, the `if` statement evaluates to `false`
and was skipped. The `elif` evaluates to `true` and was executed to
produce the output: `The number is negative`.

### If...elif...else with Error handling
Let us create a script with `if...elif...else` and error handling.

Create a script `control-flow-with-error-handling.sh` and enter the following code;

```bash
#!/bin/bash

# A script to determine if a number is positive, negative, or zero.

read -p "Enter a number: " num

# Check if input is a valid number (error handling)

if ! (( num + 0 )); then
    echo "Error: Input is not a valid number."
    exit 1
elif (( num > 0 )); then
    echo "The number is positive."
elif (( num < 0 )); then
    echo "The number is negative."
else
    echo "The number is zero."
fi
```
`(( num + 0 ))`: This forces Bash to treat `$num` as a number

If the input is not valid it evaluates as false and prints the error message.

If the input is valid it goes on to check `>0`, `<0`, `=0`

`exit 1`: Exits the code if the input is invalid

![Error Handling](if-elif-with-error.png)
------------------------------------------------------------------------

### Loops

Loops are fundamental constructs that allow us to repeat a set of
commands multiple times. Loops make it easy to repeat tasks without
writing the same code over and over again.

In Bash scripting, there are 3 primary types of loops commonly used to
repeat a set of commands multiple times based on certain conditions:

1.  `for`
2.  `while`
3.  `until`

#### For Loops

The `for` loop is used to iterate over a list of values or a range of
numbers. It is particularly useful when you know in advance how many
times you need to execute the loop body.

The `for` loop has 2 main forms: `list form` and `c-style form`.

##### 1. List Form

This form iterates over a list of items. The basic syntax is:

``` bash
for item in item1 item2 item3; do
    echo $item
done
```

-   `for`: initiates the loop, signaling the start of a block of code
    that will repeat.
-   `item`: temporary variable holding the value of each item in the
    list as the loop iterates.
-   `in`: precedes the list that will be iterated over.
-   `do ... done`: encloses the commands to be executed for each item in
    the list.

##### Example

1.  Create a script `list-form-loop.sh` and enter the following code:

``` bash
#!/bin/bash

# Looping through a list of 5 numbers.

for i in 1 2 3 4 5; do
    echo "This is number $i"
done
```

2.  Set execute permission for the script: `chmod u+x list-form-loop.sh`
3.  Run the script.

![Executing List Form](list-form-loop.png)

The code above can also be written using the syntax:

``` bash
for i in {1..5}; do
    echo "This is the number $i"
done
```

This will produce the same output as before.

##### 2. C-style Form

This style allows you to specify an initializer, condition, and
increment/decrement expression. The basic syntax is:

``` bash
for (( i=0; i<5; i++ )); do
    echo "Number $i"
done
```

-   `for (( ... ))`: starts the c-style loop in Bash.
-   `i=0`: initialization part. Before the loop starts, `i` is set to
    `0`.
-   `i<5`: condition for the loop to continue running.
-   `i++`: increment expression, executed at the end of each iteration.

##### Example

1.  Create a script `c-style-loop.sh` and enter the following code:

``` bash
#!/bin/bash

# Looping through numbers using c-style form

for (( i=0; i<5; i++ )); do
    echo "This is number $i"
done
```

2.  Set execute permission for the script: `chmod u+x c-style-loop.sh`
3.  Run the script.

![C-Style Loop Execution](c-style-loop.png)

------------------------------------------------------------------------

### Service Monitoring Script.
Let us create a script `service-check.sh` to demonstrate real world DevOps use cases using for loop.

```bash
#!/bin/bash

# service_check.sh - Checks if essential services are running.

services=("ssh" "cron" "nginx")

for service in "${services[@]}"; do
    if systemctl is-active --quiet $service; then
        echo " $service is running."
    else
        echo " $service is NOT running."
    fi
done
```
![Checking running services](service-check.png)

### Log File Analysis with Loops
Lets have another example with practical use case.

Create a script called `log_check.sh` that scans a log file for errors.

``` bash
#!/bin/bash

# log_check.sh - Scans system logs for errors.

logfile="/var/log/syslog"

if [ ! -f "$logfile" ]; then
    echo "Error: Log file $logfile not found."
    exit 1
fi

count=0
while IFS= read -r line; do
    if [[ "$line" == *"error"* || "$line" == *"failed"* ]]; then
        echo " Issue found: $line"
        count=$((count+1))
    fi
done < "$logfile"

echo "Total issues found: $count"
```
![Log analysis](log-analysis1.png)
![Log analysis](log-analysis2.png)


## Conclusion

Control flow is one of the most important aspects of Bash scripting. By
using conditional statements (`if`, `elif`, `else`, `case`) and loops
(`for`, `while`, `until`), you can build scripts that make decisions,
repeat tasks, and automate complex processes. Mastering these constructs
will allow you to write efficient, flexible, and powerful shell scripts
that save time and reduce manual effort.
