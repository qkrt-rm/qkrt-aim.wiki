# What is C++ and why use it?

C++ is a general-purpose programming language that is known for its efficiency, performance, and flexibility. It is widely used in system software, game development, real-time simulation, and high-performance applications due to its ability to manage system resources directly and its fine control over hardware. Its syntax is complex but powerful, providing developers with tools to write both low-level and high-level code.

# Setting up Your Environment

## Visual Studio Code

<details>
  <summary></summary>

To simplify development and setup, we recommend using *Visual Studio Code* as your IDE. This is because our codebase natively supports debug functionality for STM32 microcontrollers in Visual Studio Code, which you will explore in more detail later.

### Installing Visual Studio Code and Necessary C++ Extensions

Download the correct Visual Studio Code Installer for your platform at the link below:

https://code.visualstudio.com/download

Once you’ve installed and launched Visual Studio Code, click on the *Extensions* icon on the left. Search for and download the following extensions:

- *C/C++* by Microsoft
- *C/C++ Extension Pack* by Microsoft

</details>


## Setting up a Basic C++ Project in Visual Studio Code
<details>
  <summary></summary>
<aside>

This method of project setup is **not** recommended for professional projects and is strictly intended to allow you to easily test your code throughout this guide.

</aside>

Create a new folder on your computer and name it *cpp-practice*. Open that folder in Visual Studio Code and create a new file called *main.cpp*. Copy and paste the following code into that file:

- main.cpp
    
    ```cpp
    #include <iostream>
    
    int main() {
    	std::cout << "Hello, World!" << std::endl;
    	return 0;
    }
    ```
    
    Create a new folder in the root level of your project and name it *.vscode.* in that folder, create a file called *tasks.json*. Copy and paste the following json code into that file.
    
- tasks.json
    
    ```json
    {
        "version": "2.0.0",
        "tasks": [
            {
                "label": "build (debug)",
                "type": "shell",
                "command": "g++", // or your compiler (e.g., clang++)
                "args": [
                    "-g",
                    "main.cpp",
                    "-o",
                    "cpp-practice"
                ],
                "group": {
                    "kind": "build",
                    "isDefault": true
                },
                "problemMatcher": ["$gcc"],
                "detail": "Custom build task for the entire project"
            }
        ]
    }
    ```
    

Your project structure should look something like this:

<img width="444" height="168" alt="image" src="https://github.com/user-attachments/assets/167f93b1-a471-445a-b06a-cea48aace69e" />

Run the build task from tasks.json with the command `Cmd/Ctrl + Shift + B` . If you run into any errors, then you might need to download the gcc compilers for your platform from online and add the bin folder to your system PATH.

If there were no errors, you should now see an executable file was generated called *cpp-practice*, which you can run by opening a new terminal from Visual Studio Code like below and then executing the following command:

<img width="556" height="652" alt="image" src="https://github.com/user-attachments/assets/626cb98b-6780-4c17-9391-1f28069e512f" />

*terminal-user:* `./cpp-practice`

Hello, World!

If you see the text, “Hello, World!” output to the terminal, then congratulations! You’ve successfully set up your first C++ project.

---
</details>

# Basic C++ Concepts

## Variables and Data Types

<details>
  <summary></summary>

In C++, a variable is a named storage location in memory that holds a value, which can be modified during the program's execution. All variables are associated with a specific data type which determines how much memory it takes up on your computer and how its value is interpreted by your computer.

Some of the primitive data types in C++ include integer, floating point, character, boolean, and many variations/combinations of these types.

### Declaration vs Assignment vs Initialization of Variables

You have declared a variable once you’ve defined it’s type and identifier **(name of the variable).

```cpp
// Example of declaring a variable named 'x'
int x;
```

You have assigned a value to a variable once you’ve set it equal to something of the same type.

```cpp
// Example of assigning 'x' the an integer value (5)
x = 5;
```

You have initialized a variable once you’ve assigned it its first useful value.

```cpp
// Example of initializing a variable
int x = 5;
```

It’s typically best practice to initialize a variable at the same time it is declared.

### Data Types on Most Modern Machines

```cpp
// miscellaneous types
bool = true;                                     // 1 byte  == 8 bits
char = 'a';                                      // 1 byte  == 8 bits
void* = nullptr; // pointer                      // 8 bytes == 64 bits (word size)

// integer types
unsigned char = 0xff;                            // 1 byte  == 8 bits
short = 5;            unsigned short = 5;        // 2 bytes == 16 bits
int = 5;              unsigned int = 5u;         // 4 bytes == 32 bits
long = 5l;            unsigned long = 5ul;       // 8 bytes == 64 bits
long long = 5ll;      unsigned long long = 5ull; // at least as wide as long

// floating point types
float = 5.0f;                                    // 4 bytes == 32 bits
double = 5.0;                                    // 8 bytes == 64 bits
long double = 5.0;                               // at least as wide as double
```

</details>

## Operators

<details>
  <summary></summary>

C++ operators are an integral part of the type system. They are characterized by symbols that perform operations on specific types.

There are various categories of operators that exist in the C++ language:

- arithmetic: these operators consist of either one (unary) or two (binary) operands to produce a result

```cpp
// Arithmetic operators (unary -> single operand)
-a;                 // negation
a++;                // post-increment (increment happens after expression)
++a;                // pre-increment (increment happens before expression)
a--;                // post-decrement (decrement happens after expression)
--a;                // pre-decrement (decrement happens before expression)

// Arithmetic operators (binary -> two operands)
int a = 5 + 5;      // addition
int a = 5 - 5;      // subtraction
int a = 5 * 5;      // multiplication
int a = 5 / 5;      // division
int a = 5 % 5;      // modulo (returns the remainder of integer division)
```

- relational: these operators compare how values relate to one another to produce a true or false result

```cpp
// Relational operators
bool a = (x == y);  // equal to
bool a = (x != y);  // not equal to
bool a = (x > y);   // greater than
bool a = (x >= y);  // greater than or equal to= 0x5  ^ 0x5; // bit-wise XOR= 0x5  ^ 0x5; // bit-wise XOR= 0x5  ^ 0x5; // bit-wise XOR
bool a = (x < y);   // less than
bool a = (x <= y);  // less than or equal to
```

- logical: these operators produce a true or false result using logical operations on other true or false values

```cpp
// Logical operators
bool a = (x && y);  // logical AND
bool a = (x || y);  // logical OR
bool a = !x;        // logical NOT
```

- bit-wise: these operators produce an integer result using bit-wise operations on other integers

```cpp
// Bit-wise operators
int a = 0x5  & 0x5; // bit-wise AND
int a = 0x5  | 0x5; // bit-wise OR
int a = 0x5  ^ 0x5; // bit-wise XOR
int a = 0x5 << 0x5; // bit-wise shift left
int a = 0x5 >> 0x5; // bit-wise shift right
int a = ~0x5;       // one's complement (flip bits)
```

- assignment: these operators combine an arithmetic or bit-wise operation with assignment

```cpp
// Assignment operators
int a =  5;         // basic assignment
int a += 5;         // equivalent to x = x + (right side)
int a -= 5;         // equivalent to x = x - (right side)
int a *= 5;         // equivalent to x = x * (right side)
int a /= 5;         // equivalent to x = x / (right side)
int a &= 0x5;       // equivalent to x = x & (right side)
...
```

- ternary: these operators result in one of two expressions depending on a given condition

```cpp
// Ternary operator -> three operands
int a = *conditional* ? *expr1* : *expr2*;
  // if (conditional ==  true), then "expr1" gets evaluated and assigned to a
  // if (conditional == false), then "expr2" gets evaluated and assigned to a
```

</details>

## Console Output and Input

<details>
  <summary></summary>

The `iostream` header file contains code useful for handling output and input of the console. You can include it into any source file using the following syntax:

```cpp
#include <iostream>

[rest of code...]
```

Output is handled by the `cout` object in the `std` namespace (more about namespaces later). You can output the value of a variable to the console using the following syntax:

```cpp
#include <iostream>

int main() {
	const char* a = "Hello, World!";
	std::cout << a << std::endl; // std::endl returns to a new line in the console
	// use the 'std::' syntax to access objects in the scope of the std namespace
	return 0;
}
```

Input is handled by the `cin` object in the `std` namespace. You can assign a value to a variable from within the console using the following syntax:

```cpp
int a;
std::cin >> a; 
// assigns 'a' an integer value entered by the user
```

---

<aside>
<h3><mark>💡Quiz Time!</mark></h3>

Before moving on, take some time to test your knowledge on some of the concepts you’ve just learned by trying out the Coding Exercise below.

</aside>

<details>
  <summary><mark><b>Coding Exercise 1</b></mark></summary>
  <p>Copy and paste the code snippet below into a blank C++ source file:

```cpp
#include <iostream>

int main() {
    // Your code goes here

    return 0;
}
```

1. Declare two variables of type `int` with identifiers `x` and `y`. Use `std::cin` to initialize each variable.
2. Initialize a new variable `z` with the sum of `x` and `y`. Use `std::cout` to output the resulting value of `z` to the console.

<aside>

Error checking is not required for this exercise.

<details>
  <summary><mark><b>Solution</b></mark></summary>

```cpp
#include <iostream>

int main() {
		// Question 1
		int x, y;
		std::cin >> x;
		std::cin >> y;
		
		// Question 2
		int z = x + y;
		std::cout << z << std::endl;
		
		return 0;
}
```

</details>

</aside></p>
</details>

---

</details>

## Control Flow

<details>
  <summary></summary>

Conditional statements are used to execute different blocks of code based on certain conditions. C++ has the following conditional statements:

Use `if` to specify a block of code to be executed if the specified condition is `true` .

```cpp
if (condition) {
		// block of code to be executed if the condition is true
}
```

- Example
    
    ```cpp
    int a;
    std::cin >> a;
    
    if (a >= 5) {
    	std::cout << a << " is greater than or equal to five!" << std::endl
    }
    ```
    

Use `else` to specify a block of code to be executed if the specified condition is `false` .

```cpp
if (condition) {
	  // block of code to be executed if the condition is true
}
else {
	  // block of code to be executed if the condition is false
}
```

- Example
    
    ```cpp
    int a;
    std::cin >> a;
    
    if (a >= 0) {
    	std::cout << a << " is positive" << std::endl;
    }
    else {
    	std::cout << a << " is negative" << std::endl;
    }
    ```
    

You can also chain `if` and `else` statements.

```cpp
if (condition1) {
	  // block of code to be executed if condition1 is true
}
else if (condition2) {
	  // block of code to be executed if condition1 is false, but condition2 is true
}
else {
	  // block of code to be executed if condition1 and condition2 are both false
}
```

- Example
    
    ```cpp
    int a;
    std::cin >> a;
    
    if (a < 3) {
    	std::cout << a << " is a small number" << std::endl;
    }
    else if (a < 10) {
    	std::cout << a << " is a medium number" << std::endl;
    }
    else if (a < 50) {
    	std::cout << a << " is a large number" << std::endl;
    }
    else {
    	std::cout << a << " is a very large number" << std::endl;
    }
    ```
    

Use `switch` to specify blocks of code to be executed given an array of possible cases

```cpp
switch (expression) {
case x:
		// block of code to be executed if expression evaluates to x
		break;
case y:
		// block of code to be executed if expression evaluates to y
		break;
default: // (optional)
		// block of code to be executed if expression does not evaluate to any case
}
```

 you must use the `break` keyword in each `case` if you want to avoid fall-through

```cpp
switch (expression) {
case 1:
case 2:
case 3:
	// cases 1 and 2 both 'fall through' to case 3 since there is no break
	break;
case 4:
	break;
}
```

- Example
    
    ```cpp
    std::cout << "is 7 a prime number? [y/n]" << std::endl;
    
    char c;
    std::cin >> c;
    
    switch (c) {
    case 'y':
    	std::cout << "correct! :D" << std::endl;
    	break;
    case 'n':
    	std::cout << "incorrect! :(" << std::endl;
    	break;
    default:
    	std::cout << "not a valid answer." << std::endl;
    }
    ```
</details>

## Loops

<details>
  <summary></summary>

Loops are used to execute blocks of code repeatedly. There are a few different types of loops in C++, including:

`for` loops : consists of three optional statements separated by semicolons

```cpp
for (*stmt1*; *conditional*; *stmt2*) {
	// block of code
}
```

- *stmt1* : any piece of code and is executed one time before the the code block executes
- *conditional* : a condition that must be true each iteration before running the code block
- *stmt2* : any piece of code and is executed after each iteration of the code block
- Example
    
    ```cpp
    // classic for loop (prints 0 to 9 to the console)
    for (int i = 0; i < 10; ++i) {
    	std::cout << i << ' ';
    }
    ```
    

`foreach` loops : exclusively loops through each element of an iterable object, such as an **[array](https://app.notion.com/p/C-fff4fc243b648100a91bc13ff813b482?pvs=21)**

```cpp
for (auto& element : iterable) {
	// block of code
}
```

- Example
    
    ```cpp
    int arr[] = { 1, 2, 3, 4, 5 };
    
    for (int elem : arr)
    	std::cout << elem << ' ';
    std::cout << std::endl;
    ```
    

`while` loops : loops until the specified condition is false *(checked before each iteration)*

```cpp
while (condition) {
	// block of code
}
```

- Example
    
    ```cpp
    std::cout << "enter 'n' to end program" << std::endl;
    
    char c;
    std::cin >> c;
    
    while (c != 'n') {
    	std::cin >> c;
    }
    ```
    

`do` - `while` loops: loops until the specified condition is false *(checked after each iteration)*

```cpp
do {
	// block of code
} while (condition);
```

- Example — difference between `while` and `do` - `while`
    
    ```cpp
    int i = 1;
    while (i < 1) {
    	std::cout << i << std::endl;
    	++i;
    } // never executes since condition 'i < 1' is false
    
    int j = 1;
    do {
    	std::cout << j << std::endl;
    	++j;
    } while(j < 1); // executes once since 'j < 1' is never checked until here
    ```
</details>

## Arrays

<details>
  <summary></summary>

Arrays are used to store multiple values of a specified type in a single variable. Whenever you declare an array in C++, you must always specify its size at declaration in one of three ways:

```cpp
// Example of declaring an uninitialized integer array of size 5
int arr[5];

// Example of declaring and initializing an integer array of size 5
int arr[] = { 1, 2, 3, 4, 5 }; // uses an initializer list

// Combination of the previous examples (only initializes the first 5 elements)
int arr[10] = { 1, 2, 3, 4, 5 }
```

You can index (access) certain elements of the array using the subscript operator (two square brackets with an integer value in between). Arrays in C++ are zero-based, meaning that elements of an array start at index 0.

```cpp
// index:     0  1  2  3   4
int arr[] = { 1, 2, 4, 8, 16 }
int value1 = arr[0] // returns 1
int value2 = arr[4] // returns 16
```

Anytime an array is defined in one of the three ways above, you can calculate the size of the array using `sizeof`, which returns the size of a value in bytes:

```cpp
int arr[] = { 1, 2, 3, 4, 5 };

// sizeof(arr) == 5 * sizeof(int)
// sizeof(int) == 4
int n = sizeof(arr) / sizeof(int);
```

It is common to combine a loop with an array in order to traverse its elements

```cpp
int arr[] = { 1, 2, 3, 4, 5 }

// classic for loop
for (int i = 0; i < 5; ++i) {
	std::cout << arr[i] << std::endl;
}

// foreach loop
for (int elem : arr) {
	std::cout << elem << std::endl;
}
```

---

<aside>
<h3><mark>💡Quiz Time!</mark></h3>

Before moving on, take some time to test your knowledge on some of the concepts you’ve just learned by trying out the Coding Exercise below.

</aside>

<details>
  <summary><mark><b>Coding Exercise 2</b></mark></summary>
  Copy and paste the code snippet below into a blank C++ source file:

```cpp
#include <iostream>

int arr1[] = { 4, 10, 1, 5, 3 };
int arr2[] = { 6,  2, 8, 7, 9 };

int main() {
    int arr3[10];
    // Your code goes here

    return 0;
}
```

1. Concatenate the two integer arrays `arr1` and `arr2` into the array `arr3`; you can assume the length of both `arr1` and `arr2` is always 5.
    
    Once you’ve concatenated the arrays, output each element of `arr3` to the console separated by a single space (don’t worry if your solution outputs a trailing space). The expected output is:
    
    ```
    4 10 1 5 3 6 2 8 7 9
    ```
    
2. Search through `arr3` and print its highest value; you can assume all of the integers in `arr3` are positive. The expected output is:
    
    ```
    10
    ```
    
3. Bonus: Sort `arr3` using bubble sort and then print each number of the sorted array to the console separated by a single space. Below is a Python implementation of the bubble sort algorithm… try to port the python code below into C++.
    
    <img width="720" height="464" alt="image" src="https://github.com/user-attachments/assets/36c71ea4-50ed-47e7-a862-d3db380512e5" />
    
    The expected output is:

    ```
    1 2 3 4 5 6 7 8 9 10
    ```

<aside>

<details>
  <summary><mark><b>Solution</b></mark></summary>

```cpp
#include <iostream>

int arr1[] = { 4, 10, 1, 5, 3 };
int arr2[] = { 6,  2, 8, 7, 9 };

int main() {
    int arr3[10];

    // Question 1
    for (int i = 0; i < 5; ++i) {
        arr3[i]     = arr1[i];
        arr3[i + 5] = arr2[i];
    }
    for (int v : arr3) {
        std::cout << v << ' ';
    }
    std::cout << std::endl;

    // Question 2
    int max = arr3[0];
    for (int v : arr3) {
        if (v > max) {
            max = v;
        }
    }
    std::cout << max << std::endl;

    // Question 3
    bool swapped;
    for (int i = 0; i < 10 - 1; ++i) {
        swapped = false;
        for (int j = 0; j < 10 - i - 1; ++j) {
            if (arr3[j] > arr3[j + 1]) {
                // swaps arr3[j] with arr[j + 1]
                int temp = arr3[j];
                arr3[j] = arr3[j + 1];
                arr3[j + 1] = temp;
                swapped = true;
            }
        }
        if (!swapped)
            break;
    }
    for (int v : arr3) {
        std::cout << v << ' ';
    }

    return 0;
}
```

</details>

</aside></p>
</details>


---

</details>

## Functions

<details>
  <summary></summary>

### Declaration and Implementation

Functions are simply reusable blocks of code. They are are great for breaking down large tasks into smaller sub-tasks. In C++, functions are declared by defining its return type and parameters. The implementation of the function is the body of code that executes when the function is called.

```cpp
// Example of declaring a function without implementing it
void func();

// Example of declaring and implementing a function
void func() {
	// implementation
}
```

### Function Calls

calling a function is fairly straightforward. If a function does not have a return type (i.e. the function returns `void`), you can simply write the identifier of the function followed by its parameters, if any.

```cpp
void func(int n) {
	for (int i = 0; i < n; ++i)
		std::cout << "Hello, World!" << std::endl;
}

int main() {
	func(5);
}
```

if the function has a return type, you can still treat it as a function with no return type, but you can also assign a variable the return value of the function directly.

```cpp
int sum(int a, int b) {
	return a + b;
}

int main() {
	sum(5, 5); // executes the function but does nothing with the return value
	int x = sum(5, 5); // executes the function and assigns the return value to 'x' 
	std::cout << x << std::endl;
}
```

</details>

## References and Pointers

<details>
  <summary></summary>

### Basics of References

References in C++ can be thought of as an alias for an already existing variable. When you create a reference to some other variable, both the variable and the reference share the same memory, hence any changes to the reference will also apply to the variable.

```cpp
int a = 5;
int& b = a;  // the '&' symbol following a type means it's a 'reference'

b = 0

// a = 0
// b = 0
```

You cannot declare an uninitialized reference.

```cpp
int& a;  // will not compile
```

References are most commonly used when you want to use a variable as an argument to a function and want to avoid the cost of copying the variable.

```cpp
void passByValue(int b) {
	// 'a' from 'main' gets copied into 'b' from this function
}

void passByReference(int& b) {
	// 'a' from 'main' and 'b' from this function share the same memory
}

int main() {
	int a = 5;
	passByValue(a);
	passByReference(a);
}
```

As a general rule of thumb, you should **NOT** pass a datatype of size equal to or under a word size by reference. This is because CPUs are generally optimized to copy data within the range of their word size. Once we discuss structs and classes, you will start to understand this concept better.

### Basics of Pointers

Pointers are fundamental to understanding how to manage memory in C++. We often over-complicate them, but pointers are actually a very simple concept; pointers are simply integer values that corresponds to an address in memory… that’s it!

```cpp
// Example of declaring and assigning a value to a pointer variable
int a = 5;
int* pA;      // the '*' symbol following a type means it's a 'pointer'

pA = &a;      // the '&' symbol preceding a variable means "address of"
int b = *pA;  // the '*' symbol preceding a pointer "dereferences" it

//  a == 5
// pA == 0x16f5371b4 (example of memory address)
//  b == 5
```

### Arrays as Pointers

It might surprise you that arrays in C++ are simply a just pointer to the first element of the array with no knowledge of its size.

```cpp
int arr[5]; // arr == &arr[0]
```

This is a key concept to understand since whenever you pass an array to a function, it will decay to a raw pointer; because of this, the `sizeof` function I demonstrated [here](https://app.notion.com/p/C-fff4fc243b648100a91bc13ff813b482?pvs=21) no longer works as you’d expect since  `sizeof(arr)` would give you the size of a pointer type in bytes, not the array

```cpp
void func(int* arr, int n) {
	for (int i = 0; i < 0; ++i)
		std::cout << arr[i] << ' ';
	std::cout << std::endl;
}

int main() {
	int arr[] = { 1, 2, 3, 4, 5 };
	func(arr, 5);
}
```

### The `new` Keyword

There are times where you manually control the lifetime of a pointer, hence the introduction of the `new` keyword. It is essentially the C++ equivalent of `malloc` in C…

Here’s how it is used to initialize a pointer:

```cpp
int* ptr = new int;
```

**Important:** For every usage of the `new` keyword, you must use the corresponding `delete` keyword to free the memory when you’re done using it.

You can also use the `new` key word to allocate memory for multiple of the same type (an array):

```cpp
int* arr = new int[integer_value];
```

**Important:** For arrays, you must use the `delete[]` keyword instead to free all of the memory.

---

<aside>
<h3><mark>💡Quiz Time!</mark></h3>

Before moving on, take some time to test your knowledge on some of the concepts you’ve just learned by trying out the Coding Exercise below.

</aside>

<details>
  <summary><mark><b>Coding Exercise 3</b></mark></summary>
  Copy and paste the code snippet below into a blank C++ source file:

```cpp
#include <iostream>

void addFive(int x) {
		x += 5;
}

void squareEach();

int* makeArray(int n);

int main() {
		// Question 1
		int x = 5;
		addFive(x);
		std::cout << x << std::endl;

		// Question 2
		int arr1[] = { 1, 2, 3, 4, 5 };
		squareEach(arr1, 5);
		for (auto elem : arr1)
				std::cout << elem << ' ';
		std::cout << std::endl;

		// Question 3
		int n = 10;
		int* arr2 = makeArray(n);
		for (int i = 0; i < n; ++i)
				std::cout << arr2[i] << ' ';
		std::cout << std::endl;
		delete[] arr2;

		return 0;
}
```

For this coding exercise, do **NOT** change any code in the `main` function. You may, however, comment out questions that throw compilation errors.

1. Fix the error in the function `addFive` so that `x` outputs to the expected value without changing the body of the function. The expected output is:
    
    ```
    10
    ```
    
2. Finish declaring the function `squareEach` so that it takes an `int` array and its size as its two parameters.
    
    implement the function so that it squares each value in the array. The expected output is:
    
    ```
    1 4 9 16 25
    ```
    
3. Implement the function `makeArray` so that it returns a valid `int` array containing `n` values in ascending order starting from 0. The expected output is:

    ```
    0 1 2 3 4 5 6 7 8 9
    ```

<aside>

<details>
  <summary><mark><b>Solution</b></mark></summary>

```cpp
#include <iostream>

void addFive(int& x) {
	  x += 5;
}

void squareEach(int* arr, int n) {
	  for (int i = 0; i < n; ++i)
		    arr[i] *= arr[i];
}

int* makeArray(int n) {
	  int* arr = new int[n];
	  for (int i = 0; i < n; ++i)
		    arr[i] = i;
	  return arr;
}

int main() {
	  // Question 1
	  int x = 5;
	  addFive(x);
	  std::cout << x << std::endl;

	  // Question 2
	  int arr1[] = { 1, 2, 3, 4, 5 };
	  squareEach(arr1, 5);
	  for (auto elem : arr1)
		    std::cout << elem << ' ';
	  std::cout << std::endl;

    // Question 3
	  int n = 10;
	  int* arr2 = makeArray(n);
	  for (int i = 0; i < n; ++i)
		    std::cout << arr2[i] << ' ';
	  std::cout << std::endl;
	  delete[] arr2;

	  return 0;
}
```

</details>

</aside></p>
</details>

---

### Strings as `char` Arrays and `char` Pointers *— To be Implemented*

### Function Pointers *— To be Implemented*

</details>

## Classes and Structs

<details>
  <summary></summary>

### Declaration and Implementation

The `class` and `struct` keywords are fundamental to defining data structures. They are fundamentally the exact same thing, except having different default visibility modes.

The general form of all classes and structs are shown below:

```cpp
class TypeName {
public:
	TypeName();                              // constructor
	...                                      // optional constructors
	~TypeName();                             // destructor

	void memberFunction();
public:
	int publicMember;
private:
	int m_privateMember;
};
```

### Constructors

When using either classes and structs, there are several circumstances in which an object needs to be constructed a certain way. Constructors are how you define this behaviour and below are examples of all type of constructors:

```cpp
class Foo {
	Foo();                          // base constructor
  Foo(int param);                 // parameterized constructor

  Foo(const Foo& other);          // copy constructor
  // Foo& operator=(Foo& other);  // copy assignment operator

  Foo(Foo&& other);               // move constructor
  // Foo& operator=(Foo&& other); // move assignment operator

  ~Foo();                         // destructor
};
```

- Constructor: defines the most basic way the object can be created. can *optionally* take in parameters…
    
    ```cpp
    class Foo {
    public:
    	Foo() {
    		x = 0;
    		y = 0;
    	}
    	Foo(int a, int b) {
    		x = a;
    		y = b;
    	}
    private:
    	int x, y;
    };
    
    int main() {
    	Foo a;       // constructor called
    	Foo b(1, 2); // corresponding parameterized constructor called
    }
    ```
    
- Copy Constructor: defines how the object should be constructed out of another object of the same type…
    
    ```cpp
    class Foo {
    public:
    	Foo() {
    		x = 0;
    		y = 0;
    	}
    	Foo(const Foo& other) {
    		x = other.x;
    		y = other.y;
    	}
    	int x, y;
    };
    
    int main() {
    	Foo a;     // constructor called
    	Foo b = a; // copy constructor called
    }
    ```
    
- Move Constructor: defines how the object should enable the resources of a temporary object without copying
    
    ```cpp
    class Foo {
    public:
    	Foo(int a, int b) {
    		x = a;
    		y = b;
    	}
    	Foo(Foo&& other) {
    		x = other.x;
    		y = other.y;
    		other.x = 0;
    		other.y = 0;
    	}
    
    	int x, y;
    };
    
    int main() {
    	Foo temp;               // constructor called
    	Foo b(std::move(temp)); // move constructor called
    	// 'temp' should not be used anymore
    	// 'b' is the new 'temp'
    }
    ```
    

### The `explicit` Keyword

Used to prevent the compiler from performing implicit type conversions for constructors or conversion operators. It ensures that objects are only created or converted when explicitly specified by the programmer, avoiding unintentional or implicit conversions that might otherwise happen automatically.

```cpp
struct Foo {
	int x;
	Foo(int x) :x(x) { }
};

struct Bar {
	int x;
	explicit Bar(int x) :x(x) { }
};

int main() {
	Foo a = 5;  // '5' implicitly converts to a Foo object
	Bar b = 5;  // will not compile
}
```

### Visibility modes

Visibility modes govern what members of a class can or can’t be seen from certain points of view. There are three visibility modes a class can have:

The `public` visibility mode is the least secure of the visibility modes. Everything under this visibility mode can be accessed using the dot operator.

```cpp
class Foo {
public:
	int x, y;
};

int main() {
	Foo a;  // default constructor called (does nothing)
	a.x = 5;
	a.y = 10;
}
```

The `private` visibility mode is the most secure of the visibility modes. Only member functions can see other private member functions or variables.

```cpp
class Foo {
private:
	void memberFunc() { x = 5; }  // legal access of 'x'
	int x;
};

int main() {
	Foo a;
	a.x;  // illegal access of 'x' (will not compile)
}
```

The `protected` visibility mode is only secure from outside of itself and other derived classes; this ties into inheritance and polymorphism which will be covered later.

```cpp
class Base {
protected:
    int x = 5;
};

class Derived : Base {
private:
    void f() { x = 5; }  // legal access of 'x'
};

int main() {
    base a;
    a.x;  // illegal access of 'x' (will not compile)
    
    derived b;
    b.x;  // illegal access of 'x' (will not compile)
}
```

### The Arrow Operator

When dealing with classes and structs as pointers, you may still want to access their members; in this case, you would use the arrow operator which will dereference the object for you:

```cpp
struct Foo {
	int member;
};

int main() {
	Foo a;
	Foo* pA = &a;
	pA->member;  // equivalent to (*pA).member;
}
```

### Operator Overloading

In C++, you can define the behaviour that an operator has on two datatypes by using operator overloading. This is the general syntax for an operator overload:

```cpp
struct Foo {
	int x;
	Foo() :x(5) {}
	void operator+=(const Foo& other) {
		x += other.x;
	}
};

int main() {
	Foo a;
	a += a;
}
```

### The `this` keyword

When calling a member function of a class or struct, there is an implicit parameter referred to using the `this` keyword. It can be defined as a pointer to the current instance, hence you must use the arrow operator to access its members.

```cpp
struct Foo {
	int x;
	Foo(int x) {
		x = x;       // does not initialize member variable 'x'
		this->x = x; // initializes member variable 'x'
	}
};

int main() {
	Foo a(5);
}
```

### The `friend` Keyword

allows you to create non-member functions that have access to the private members of a class.

```cpp
class Foo {
public:
	Foo(int x) :m_x(x) { }
private:
	friend int func(const Foo& foo);
	int m_x;
};

int func(const Foo& foo) {
	return foo.m_x * 2;  // legal access of 'm_x'
}

int main() {
	Foo foo(5);
	int x = func(foo);  // x == 10
}
```

### Inheritance and Polymorphism *— To be Implemented*

 

---

<aside>
<h3><mark>💡Quiz Time!</mark></h3>

Before moving on, take some time to test your knowledge on some of the concepts you’ve just learned by trying out the Coding Exercise below.

</aside>

<details>
  <summary><mark><b>Coding Exercise 4</b></mark></summary>
  Copy and paste the code snippet below into a blank C++ source file:

```cpp
#include <iostream>

class Foo {
public:
    // Your code goes here:
    
public:
    void IncrZ() { (*m_z)++; }
		void Print() const {
        std::cout << m_x << ", " << m_y << ", ";
        if (m_z) std::cout << m_z << ": " << *m_z << '\n';
        else     std::cout << m_z << ": null\n";
    }
private:
    int m_x, m_y;
    int* m_z;
};

int main() {
    std::cout << "Question 1\n";
    Foo a(1, 2);
    a.Print();

    std::cout << "\nQuestion 2\n";
    Foo b = a;
    b.IncrZ();
    a.Print();
    b.Print();

    std::cout << "\nQuestion 3\n";
    a += b;
    a.Print();

    std::cout << "\nBonus Question" << std::endl;
    Foo c(std::move(a));
    a.Print();
    c.Print();

    return 0;
}
```

For this coding exercise you will **NOT** be changing any code in the `main` function:

1. Create a constructor for `Foo` that takes two integers `x` and `y` as parameters:
    - Initialize the corresponding member variables `m_x` and `m_y` with those parameters
    - initialize `m_z` using the `new` keyword and have it dereference to the sum of `x` and `y`.
2. Create a copy constructor for `Foo` . Keep in mind that `m_z` is a pointer, and we don’t want multiple instances of `Foo` sharing a pointer to the same memory.
3. Create an operator overload for the addition assignment operator ( `+=` ) that returns `void` and  takes in a `const Foo& other`  as its parameter:
    - Add the corresponding member variables of `other` to the member variables `m_x` and `m_y`
    - Do the same for `m_z` keeping in mind that `m_z` is a pointer type
4. Bonus: Create a valid move constructor for `Foo`

The expected output for the entire program is:

```cpp
Question 1
1, 2, 0x29d1ea72ac0: 3

Question 2
1, 2, 0x29d1ea72ac0: 3
1, 2, 0x29d1ea72ae0: 4

Question 3
2, 4, 0x29d1ea72ac0: 7

Bonus Question
0, 0, 0: null
2, 4, 0x29d1ea72ac0: 7
```

note: the memory addresses above may not match the memory addresses your program outputs

<aside>

<details>
  <summary><mark><b>Solution</b></mark></summary>

```cpp
#include <iostream>

class Foo {
public:
    // Question 1
    Foo(int x, int y)
            :m_x(x), m_y(y) {
        m_z = new int(m_x + m_y);
    }
    // Question 2
    Foo(const Foo& other)
            :m_x(other.m_x), m_y(other.m_y) {
        m_z = new int(*other.m_z);
    }
    // Question 3
    void operator+=(const Foo& other) {
        m_x += other.m_x;
        m_y += other.m_y;
        *m_z += *other.m_z;
    }
    // Bonus Question
    Foo(Foo&& other)
            :m_x(other.m_x), m_y(other.m_y), m_z(other.m_z) {
        other.m_x = 0;
        other.m_y = 0;
        other.m_z = nullptr;
    }
public:
    void IncrZ() { (*m_z)++; }
    void Print() const {
        std::cout << m_x << ", " << m_y << ", ";
        if (m_z) std::cout << m_z << ": " << *m_z << '\n';
        else     std::cout << m_z << ": null\n";
    }
private:
    int m_x, m_y;
    int* m_z;
};

int main() {
    std::cout << "Question 1\n";
    Foo a(1, 2);
    a.Print();

    std::cout << "\nQuestion 2\n";
    Foo b = a;
    b.IncrZ();
    a.Print();
    b.Print();

    std::cout << "\nQuestion 3\n";
    a += b;
    a.Print();

    std::cout << "\nBonus Question" << std::endl;
    Foo c(std::move(a));
    a.Print();
    c.Print();

    return 0;
}
```

</details>

</aside></p>
</details>

---

</details>

# Multiple Files and Preprocessor Directives

<details>
  <summary></summary>

```cpp
#pragma once

int sum(int a, int b);
```

```cpp
#include "sum.hpp"

int sum(int a, int b) {
	return a + b;
}
```

```cpp
#include <iostream>
#include "sum.hpp"

int main() {
	std::cout << sum(2, 3) << std::endl;
  // output: 5
}
```
</details>

# Template Functions and Classes

<details>
  <summary></summary>

```cpp
#include <iostream>

template<typename T>
void print(const T& out) {
	std::cout << out << std::endl;
}

int main() {
	print(5);      // int
	print('5');    // char
	print("five"); // const char*
}
```

---

</details>

# Happy Coding!

Thank you for referring to this C++ guide! I hope it answers most of your questions and that it serves you well during development.