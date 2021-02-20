# Year 2021

Pass by references vs pointers: use references whenever you can (preferred), and pointers when you have to.

The best way to return multiple values from a function: define a struct instead of using tuples, etc.



# C++ Basic Note

```c++
/* compile, link and run */

g++ -o executable.exe code1.cpp code2.cpp
g++ -o executable.exe code1.cpp code2.cpp -std=c++11  // for some IDEs

./executable.exe arg1 arg2 ...
./executable.exe < in > out  // executable.exe reads data from "in" and redirects output to "out"


/* exit status */

g++ -o executable.exe main.cpp
./executable.exe
echo $?  // exit status = the return value of the `int main()` function


/* the main() function */

int main(int argc, char** argv) {
    ...
    // argc (arg count) takes in the total number of arguments from the command line + 1 (the script name)
    // argv (arg vector) stores all arguments as a vector of strings (the script name is prepended to the vector)
}

// char* is a pointer to the (const) string literal
// char** or char*[] is a vector of char*

int main(int argc, char* argv[]) {
    ...
    // `char** argv` and `char* argv[]` are exactly equivalent, both are vector of strings
}

int main(int argc, char* argv[], char* envp[]) {
    ...
    // `envp` is another optional argument which contains environment variables
    // we must not use `argv` or `envp` in calls to `system()` where there is a huge security hole
}

// by default, command line arguments are divided by spaces.
// if we want an argument to include a space, it must be typed in double quotes.

./executable.exe "hello world" and -a -b -c
// argc = 6
// argv[0] = ./executable.exe
// argv[1] = hello world
// argv[2] = and
// argv[3] = -a
// argv[4] = -b
// argv[5] = -c


/* a message box in windows */

#include <windows.h>
int main() {
    MessageBoxA(NULL, "Hello, world!", "Message", MB_ICONINFORMATION);
    return 0;
}


/* compiled languages */

// Such as C, C++, C#, Objective-C, Pascal, Scala, Swift, Erlang, Haskell, Rust, PL/SQL and Go, are written in a code that can be executed directly on a computer's processor. This is because a compiler has translated the code into the computer's "native" language up front, well before the program is even run. This process can take many passes before it is optimized as machine code, but the output is always code that is ready to be executed and that executes efficiently, as a result.


/* interpreted languages */

// Such as Java, JavaScript, PHP, Perl, Python and Ruby, are not already in "machine code" prior to runtime. Unlike compiled languages, an interpreted language's translation doesn't happen beforehand. Translation occurs at the same time as the program is being executed. Interpreted languages have a major advantage: they are portable, which means they can run on different operating systems and platforms. Interpreted languages were once known to be significantly slower than compiled languages. But, with the development of just-in-time compilers(JIT), that gap is shrinking.


/* primitive types */

char  // 1 byte = 8 bits = 256(2^8) possible values
int   // 4 bytes = 32 bits = 4,294,967,296 possible values
int   // by default, a 32-bit int is signed, half are positve, half are negative, values: -2,147,483,648 ~ 2,147,483,647
      // all numbers with the most significant bit equal to 1 are negative, this encoding is called two’s complement
      // for example, binary (1011) = -(1 * 2^3) + (0 * 2^2) + (1 * 2^1) + (1 * 2^0) = -5 in decimal
      // to represent negative X, take the bits for X, flip them (turn 0s into 1s and 1s into 0s), and then add 1
      // for example, number 5 (0101) -> flip the bits (1010) -> add 1 (1011) = -5

unsigned int  // for unsigned ints, all values are positive numbers, values: 0 ~ 4,294,967,295
short int     // 2 bytes = 16 bits, same as int, can be signed or unsigned
long int      // 4 bytes = 32 bits, same as int, just use int

long long int  // 8 bytes = 64 bits, -(2^63) to (2^63)-1
unsigned long long int  // the biggest integer type in standard C++, hold numbers from 0 to 18,446,744,073,709,551,615

float        // 4 bytes = 32 bits, floating point numbers are represented using scientific notion in base 2 (IEEE Standard)
             // the most significant bit is the sign bit, next 8 bits encode the exponent, lowest 23 bits encode the mantissa
             // the formula is: (-1)^s * m * 2^e, where m: mantissa or significand, e: exponent
             // when s = 1, the number is negative. when s = 0, the number is positive.
             // float is for single-precision floating point numbers
             // must bear in mind that floating point numbers are only approximate and imprecise, don't apply == on them
             // for detail: https://blog.csdn.net/jvandc/article/details/81176294
double 	     // 8 bytes = 64 bits, double is for double-precision floating point numbers
long double  // 12 bytes = 96 bits
wchar_t 	 // 2 or 4 bytes, 1 wide character

// each type has a set size creates a limit on the smallest and largest possible number that can be stored, so we must be careful with assignment, type convertion or computation, in order to prevent overflow/underflow.

sizeof(int)  // sizeof() returns the size (number of bytes) of a type/variable/expression, where 1 byte = 8 bits
sizeof(obj)  // the result of sizeof() might differ depending on the compiler/platform(32-bit or 64-bit architecture)


/* include headers */

#include "Class.h"  // user-defined headers use "Class.h"
#include <iomanip>  // standard library headers typically use <>
#include <fstream>  // #include is a pre-process, not c++ code, so there's no semicolon ; at the end


/* define constants */

#define PI 3.14          // C style pre-process, define as a macro
const double PI = 3.14;  // C++ style declaration, define as a variable


/* why never use block comments in between lines of code? */

/* the 2nd block comment will fail
cout << "Hello";  /* the 1st block comment */
cout << "World";
*/


/* output numbers as hexadecimal */

#include <iostream>
#include <iomanip>  // control input/output style
using std::cout;
using std::endl;
using std::hex;  // hexadecimal

int main() {
    int a = 22;  // hexadecimal value is 16
    cout << hex << a << endl;
    return 0;
}


/* output numbers and round to 2 decimal places */

#include <iostream>
#include <iomanip>
#include <cmath>
using namespace std;

int main() {
    double a, b;
    cin >> a >> b;
    double c = sqrt(pow(a,2) + pow(b,2));
    cout.setf(ios::fixed);  // activate ios::fixed, which is disabled by default
    cout << setprecision(2) << (a + b + c) << endl;  // 12.00
    cout.unsetf(ios::fixed);  // deactivate, setprecision(2) won't work now
    cout << setprecision(2) << (a + b + c) << endl;  // 12
    return 0;
}


/* `switch case` indentation style */

// - in "switch-case" statement, case must be char/int, must not be float/double/string
// - for string, just use if-else, although string can be converted to int using enum/hash, it's not recommended
// - case cannot be floating point numbers because they are approximate, not precise, # of significant digits varies from time to time
// - given the property of floating point numbers, you should not apply "==" operator on them as well
// - true > 0, false == 0
// - there must be a `break;` at the end of every case branch, otherwise the program will continue to succeeding cases

switch (operator) {
    case '+':
        cout << "=" << first + second << endl;
        break;  // without break, execution will step into every case branch succeeding the currently activated one
                // including the default branch
    case '-':
        cout << "=" << first + second << endl;
        break;
    default:
        cout << "ERROR!" << endl;
}


/* infinite loops, use `Ctrl+C` to break */

for (;;) {
    ....
}

while (true) {
    ....
}


/* pass a function as an argument of another function */

float f(int x) {
    return x + 1;
}

int g(float (*f)(int), int a) {  // the address of f() will be passed to g()
    return (*f)(a);  // that's why we write (*f)
    // in fact, the argument `float (*f)(int)` is a function pointer
}

int main() {
    g(f, 1);  // pass the function name, which is the same as the function address
    return 0;
}


/* caveat of deep copy */

// if a class has pointers or any runtime allocation of the resource like file handle, a network connection..etc, we must define our own copy constructor to make a **deep copy**, which means that pointers (or references) of copied object point to new memory locations.


/* visit objects inside nested name spaces */

namespace Outer {
    namespace Inner {
        class Class {
            ...
        };
    }
}

Outer::Inner::Class;


/* why should we avoid `using namespace std;`? */

// `using namespace std;` is considered bad practice because it can cause duplicate names. instead, use `std::cout`, `std::cin` directly, or write `using namespace std;` locally inside the `int main()` function rather than globally. Check this post:

// https://stackoverflow.com/questions/1452721/why-is-using-namespace-std-considered-bad-practice


/* forward class declaration */

class B;

class A {
public:
    void function1(B b);
};

class B {
public:
    void function2(A a);
};


class A;

class B {
    A h;  // will throw error because class A not yet fully implemented
    A& h;  // but it's OK to declare a reference to A
};

class A {
    B& h;
};


/* when to use `struct` rather than `class`? */

class A {
    int a, b;  // by default, members are private, invisible to outside
};

struct A {
    int a, b;  // by default, members are public, visible to outside
};

class B : A {
    // by default, class inheritance is private inheritance
};

struct B : A {
    // by default, struct inheritance is public inheritance
};

// in C++11, struct is very similar to class, struct can also have member functions (but not recommended to do so)
// in practice, we only use struct to hold simple public member variables, otherwise write a class


/* why should we use `static_cast` for type conversion? */

(int)x  // not recommended
static_cast<int>(x)  // recommended

// https://stackoverflow.com/questions/103512/why-use-static-castintx-instead-of-intx


/* array as a function argument */

// C++ does not allow to pass an entire array as an argument to a function. However, You can pass a pointer to an array by specifying the array's name. When the function is called, array arguments are implicitly adjusted to pointer arguments, so `func(int a[])` is equivalent to `func(int* a)` as `int a[]` is adjusted to `int* a`. Note however that `int a[10]` is not equivalent to `int* a`. In fact, when we pass the array's name as an argument to the function, what's really being passed is the **address** of the array, and this call is similar to call by reference. As a result, if we have mutated the array inside the function's body, this change will also be applied to the real array outside the function.

// The address of the array is the address of its first element, which specifies the start position of the array, but not the length, that's why we always pass the array's length "n" as an extra argument. To ensure "n" is non-negative and large enough to hold a possibly very long array, use `size_t` as its type. `size_t` is an unsigned int with the right number of bits to describe the size or index of an array, it could be unsigned int or unsigned long depending on your compiler and OS platform.

void func1(int a[10]) {  // sized, NOT equivalent to func1(int* a)
    ...
}

void func2(int a[]) {  // unsized, equivalent to func2(int* a)
    ...
}

void func3(int b[][4]) {  // 2-dimensional array
    ....
}

int a[10];
int b[3][4];

func1(a);  // pass array's name directly to the function call
func2(a);  // array's name can be used as a pointer(but not essentially a real pointer)
func3(b);

// if the array argument is unsized, C++ will not perform any boundary checks
// in this case, we must pass the array size as a supplementary argument
void sort(int data[], int length) {}
double average(int arr[], int size) {}


/* C style strings - arrays (mutable), memory address in the stack */

char string[] = {'H','e','l','l','o','\0'};  // essentially it's a char array
char string[] = "Hello";  // as a shorthand, we can write like this
string[0] = 'w';  // the string is mutable because arrays are mutable

char str[11]      // 1 string, length <= 10 (we write 11 because there's an extra '\0' character)
char arr[10][21]  // 10 strings, each has length <= 20 (we write 21 because there's an extra '\0' character)
arr[0]  // the 1st string in the array
arr[9]  // the last string in the array

char str[3] = "abc";  // error, because maximum length is 2 but received 3


/* C style strings - pointers (immutable), memory address in literals pool */

char* string = "Hello";  // this string is a pointer that stores the address of "Hello"
                         // "Hello" is a string literal in the memory pool, it's immutable

cout << static_cast<const void *>(string) << endl;  // address of string
cout << &"Hello" << endl;  // address of "Hello" = address of string

string[0] = 'h';  // Segmentation Fault, the string value cannot be mutated
const char* string = "Hello";  // it's a good habit to write `const char*` since it's immutable


/* Summary: C style strings */

// in practice, we prefer to use arrays as C style strings because it's mutable, but this is dangerous and we have to make sure that the array has enough space. C++ does not check array boundaries, if it's out of bound, this will lead to the so-called segmentation fault. On the other side, we also need to care about the caveats of using pointers as C style strings. Even though the `char*` string is immutable, the program still compiles when we attempt to mutate the string, and it is going to crash only at runtime. As a good programming habit, we should always use the `const` keyword before a `char*` string, so that the program will not compile when we try to mutate it.

char* string = "Hello";
string[2] = 'x';  // program will crash immediately at runtime

const char* string = "Hello";
string[2] = 'x';  // program won't compile, we will notice this error at compile time


/* C style strings manipulation */

// internally, every string ends with '\0', so 'S' is not the same as "S", which is actually 'S' + '\0'.

#include <cstring>  // google string.h for more

strlen(string);
strcpy(to, from);  // make sure string "to" is long enough to hold "from"
strcmp(s1, s2);    // returns a positve if s1 > s2, a negative if s1 < s2, and 0 if s1 == s2
strcat(s1, s2);    // concat s1 = s1 + s2, make sure s1 is long enough

// must always use strcmp() to compare two strings to see if they are equal
// the == operator only checks if two strings are pointing at the same place (pointer equality)
char str1[] = "Hello";
char str2[] = "Hello";
strcmp(str1, str2);  // returns 0
str1 == str2  // returns false because str1 and str2 have different addresses
strcasecmp(s1, s2);  // this function performs case-insensitive comparison (A == a)

char x;
cin >> x;
int ascii = static_cast<int>(x);  // every char has an ascii value

if (ascii >= 48 && ascii <= 57) { cout << "0-9 digit" }
if (ascii >= 65 && ascii <= 90) { cout << "upper case letter" }
if (ascii >= 97 && ascii <= 122) { cout << "lower case letter" }


/* C++ style strings - the `string` class */

#include <string>   // more convenient and safer than using char[]
using std::string;  // do not miss this

string input;
cin >> input;  // ok
scanf("%s", &input);  // no, c++ style string does not work with scanf("%s")

string str1 = "Hello";
string str2 = "World";
string str3;

str1[0]  // 'H'
str2[2]  // 'r'
str3 = str1;  // copy
str3 = str1 + str2;  // concat
cout << (str1 < str2) << endl;  // compare
cout << str3.length() << endl;  // string length
cout << str3.size() << endl;  // string length

string sub = str1.substr(2,3);  // "llo", substr(pos, length)
str2.insert(5, "Craft");  // "WorldCraft", insert(pos, string)

string str4 = "1234567890";
size_t pos = str4.find('5');  // find
if (pos != std::string::npos) {  // npos = -1
    cout << "Found at position: " << pos << endl;  // pos = 4
} else {
    cout << "Not found!" << endl;
}

str4.replace(0, 5, "abcde");  // "abcde67890", replace(pos, length_of_portion, string_to_replace)


/* C style input/output */

// `scanf(), printf()` could cause buffer overflow security problems, which makes your code vulnerable to attacks. However, they are very good at handling formatted input and output, and they are much faster than `cin, cout`. Note that some compilers and IDEs such as Visual Studio may not support `scanf()`, you have to add `#define _CRT_SECURE_NO_WARNINGS` at the beginning of the file to use it.

#include <cstdio>
#define _CRT_SECURE_NO_WARNINGS

int i, j;
char c;
char s[10];  // make sure scanf() will not overflow
float f;

scanf("%d", &i);
scanf("%c", &c);
scanf("%s", &s);  // "%s" format can only be stored in C style strings
scanf("%f", &f);
scanf("%d %d", &i, &j);  // scan multiple user inputs in one line
printf("%.2f", i);

int year, month, day;
scanf("%d-%d-%d", &year, &month, &day);  // must call by reference(address)
printf("%d-%d-%d", year, month, day);

//! if user input is too long to be held in string[10] -> segmentation fault
char string[10];  // make sure the array is long enough
scanf("%s", &string);
scanf("%s", string);  // this also works because array's name = array's address

// printf() outputs directly to the console, sprintf() outputs to a string variable
char information[100];  // make sure the array is long enough, otherwise segmentation fault
sprintf(information, "%s is a %s. He is %d-year-old.", name, gender, age);
cout << information << endl;

// printf() can be susceptible to security vulnerability, such as format string attacks:
// https://en.wikipedia.org/wiki/Uncontrolled_format_string
printf(userInput);  // risky, what if userInput is "select * from user_roles;" or "rm -rf *" or contains ("%d", password)?
printf("%s", userInput);  // safer

for (int i = 1; i <= 10; i++) {
    printf("%d ",i);
    fflush(stdout);  // without fflush(), will not print to screen at once (saved in buffer)
    sleep(1);
}


/* C++ style input/output */

// unless you need to handle very complicated input/output formats, or you are concerned about speed and time limit, using `cin, cout` is always a better option because they are secure, robust and powerful.

cin         // an object of type istream
cout        // an object of type ostream
cerr, clog  // the other two ostream objects

cout << endl;  // "endl" ends the current line and flushes the cout buffer
cout << '\n';  // '\n' also ends the line but does not flush the buffer, take care
cout << '\a';  // beep or alarm

// when you debug with "cout", always add "endl" to flush the stream
// otherwise sth could be left in the buffer and mislead you
cout << var << endl;  // debug mode

cin >> v1 >> v2;  // chain
while (cin >> value)  // test the state of the istream object cin (valid/invalid)

string line;
while (getline(cin, line))  // read in a whole line, including spaces
                            // press Enter to input a new line, press Ctrl + Z followed by Enter to finish input


/* substitutes for raw C++ arrays */

// http://www.cplusplus.com/reference/vector/vector/

#include <array>    // a static substitute for raw C++ arrays
#include <vector>   // a dynamic substitute for raw C++ arrays
using std::vector;  // do not miss this

vector<int> vec;         // unsized
vector<int> vec(10);     // sized
vector<int> vec(10, 1);  // sized and initialized all to 1
vector<int> vec = {1, 2, 3, 4, 5};
vector<vector<int>> matrix(10);  // nested vector as a matrix with 10 rows

// to iterate over a vector
void print(vector<int>& numbers) {
    for (auto iter = begin(numbers); iter != end(numbers); iter++) {
        cout << *iter << endl;
    }
}

// in C++11
void print(vector<int>& numbers) {
    for (auto i : numbers) {
        cout << i << endl;
    }
}


/* template keyword */

template<typename T>  // preferred way
template<class T>  // avoid use


/* void pointer - can later be assigned the value of any other pointers */

void* vp;
int* p = &"123";
vp = p;  // it's ok to assign any pointer to vp

void* vp;
int* p = &"123";
p = (int*) vp;  // when vp is assigned to other pointers, explicit type conversion is necessary in C++ (not in C)

// void* is a pointer to an unspecified type of data, it's used to write generic functions in C
// however, void* is also dangerous, in C++, we prefer to use template T for generic functions

int func(const void* vp) {
  const int* p1 = (int*) vp;  // void* can be typcasted to any type
  const char* p2 = (char*) vp;
  ...
}

int* x = (int*) malloc(sizeof(int) * n);  // malloc() returns void* which can be typecasted to any type
double* x = (double*) malloc(sizeof(double) * n);


/* null pointer - a pointer that points to nowhere but the type is already determined */

int* ptr = 0;
int* ptr = NULL;  // same as above
double* ptr = NULL;

using std::nullptr_t;
int* ptr = nullptr;  // same as int* ptr = 0;


/* bitwise operations on numbers */

int a = 2;
int b = 3;

printf("%d\n", a & b);   // bitwise AND
printf("%d\n", a | b);   // bitwise OR
printf("%d\n", a ^ b);   // bitwise XOR
printf("%d\n", ~a);      // bitwise NOT
printf("%d\n", a << 1);  // <- shift
printf("%d\n", a >> 1);  // -> shift


/* arrays and pointers */

// array's name can be used as a pointer which points to the first element in the array. Note however that array's name is not the same as a real pointer, it is just that C++ allows us to use it like a constant pointer.

int a[10];
cout << *(a) << endl;      // a[0]
cout << *(a + 1) << endl;  // a[1]
cout << a + 2 << endl;     // &a[2]
a = &"123";  // no way


/* function pointers */

// function pointers are very useful in functional programming, that is, pass a function type as an argument of another function

int myFunc(double x) {
    return (x > 0.0 ? 1 : -1);
}

// declare a function pointer fp with typedef (recommended)
typedef int (*intDoubleFunction)(double);  // define a type, now intDoubleFunction is a pointer type of a specific function type
intDoubleFunction fp;  // declare fp, now fp is a concrete function pointer of that pointer type
fp = myFunc;  // assign a value (a concrete function address) to fp
fp = &myFunc;  // don't write this because function names are essentially the same as function addresses
intDoubleFunction fp = myFunc;  // we can declare fp and assign value to it in one line

// declare a function pointer fp without typedef (not recommended)
int (*fp)(double);  // this looks concise but it's less straightforward, and the code is not reusable
fp = myFunc;  // if we need to declare many function pointers fp1, fp2, ..., we have to repeat our code many times

fp = myFunc;
fp(0.25);  // equivalent to myFunc(0.25)

int f(int (*fp)(double), int x) {
    return (*fp)(x);  // we can extract fp before making a call
    return fp(x);  // this also works because both (*fp) and fp in essense represent the function address
}
f(someIntDoubleFunction, 10)


/* object pointers */

Point p;
Point* ptr = &p;
// next 2 lines are equivalent
cout << ptr->getX() << endl;
cout << p.getX() << endl;


/* `this` pointer */

// inside a class, C++ renders an implicit object pointer `this` for every **non-static** member function.

void Point::setX(int new_x) {
    x = new_x;  // the argument's name is sometimes verbose
}

void Point::setX(int x) {
    this->x = x;  // by using this, we don't need to come up with a new name for the argument
}


/* C style dynamic memory allocation */

// the return type of `malloc()` is `void *`, so we have to apply explicit type conversion on it before assigning it to other pointers. `malloc()` only allocates space but does not create instances. If we want to create object instances while sticking to the C style `malloc()`, then we must use the placement `new` operator, the syntax is `new(address) Object();`.

int* p = (int*) malloc(sizeof(int));  // explicit type conversion
int* p = new int;  // C++ equivalent

int* p = (int*) malloc(n * sizeof(int));  // explicit type conversion
int* p = new int[n];  // C++ equivalent

free(p);  // free memory
delete p;  // C++ equivalent
delete[] p;  // C++ equivalent

Point* p = (Point*) malloc(sizeof(Point));  // allocate memory space
new(p) Point();  // placement new to create an instance

Point* p = new Point();  // C++ equivalent to the above 2 lines combined


/* C++ style dynamic memory allocation */

// `new` and `delete` must be paired, and vice versa. Never `delete` twice, never `delete` without `new`, otherwise the consequence is unknown. Memory allocated for a variable is in the stack, it cannot be freed using `delete`, memory allocated using `new` is in the heap (free store), and it's the programmer's responsibility to `delete` it after use in order to prevent memory leaks. For large piece of data, using `new` to allocate memory can help save memory because dynamic binding at runtime is better than static binding at compile time. The C style `malloc` can only allocate space, but C++ `new` can allocate space and create object instances at the same time.

int* pt = new int;     // allocate space for an int at runtime, not initialized
int* pt = new int(2);  // initialize with int 2
int* pt = new int();   // initialize with int 0
*pt = 1001;    // store a value there
delete pt;     // free memory (clear data in that address), but pt still points to that address
pt = nullptr;  // reset to NULL pointer

Point* p = new Point(0,0);  // allocate space and create an instance
delete p;

int tacos[10];  // static binding, size fixed at compile time
int* pz = new int[size];  // dynamic binding, size set at run time
delete[] pz;


/* constant pointers and pointer constants */

// 'const' before '*', this is a constant pointer
int n = 10, m = 100;
const int* p = &n;
int const* p = &n;

// the value of the variable it points to cannot be changed via this pointer
// but of course it can be changed in other ways
// and the pointer can also points to other addresses
*p = 5;  // not allowed
n = 6;   // allowed
p = &m;  // allowed

// 'const' after '*', this is a pointer constant
int* const p = &n;

// we cannot make it point to other addresses
// but the value of the variable it points to can be changed via it
*p = 8;  // allowed
p = &m;  // not allowed

const int* const p = &n;  // neither the address nor the value it points to can be changed
n = 999;  // but of course the value it points to can always be changed in other ways


/* C++ standard sort - `std::sort` in <algorithm> */

#include <vector>
#include <algorithm>
using std::vector;
using std::sort;

vector<int> vec = { 2, 4, 5, 3, 1 };
sort(begin(vec)
    ,end(vec)
    ,[] (int x, int y) { return x >= y; }  // compare function
    );


/* C macros */

// C macros are not C++ code so there's no semicolon ; at the end of line
// C macros should be defined all in CAPITALIZED LETTERS, they are aliases of what follows them
// defined C macros will be pre-processed before compile time, which saves time for program execution
// for this reason, it's recommended to define constant components in your code as C macros to improve .exe performance
#define PI 3.14  // PI in our code will be replaced by 3.14
#define EPSILON 1e-6  // EPSILON in our code will be replaced by 1e-6
#define MAX(a,b) a>b?a:b  // MAX(x,y) in our code will be replaced by x>y?x:y


/* #include guards */

#ifndef <token>
// code
#else
// code to include if the token is defined
#endif

/* regex */

https://www.runoob.com/regexp/regexp-syntax.html
https://www.cnblogs.com/zery/p/3438845.html
https://blog.csdn.net/qq_34802416/article/details/79307102
https://www.cnblogs.com/jerrywossion/p/10086051.html


sizeof(bool), sizeof(int)  // size of a data type in bytes
#pragma once  // replacement for the old-school #ifndef guard

/* lambda expressions */

// the type of a lambda expression is not fixed, different lambda expressions may have different types
// for example, a lambda expr which takes in a double and returns an int has the type std::function<int(double)>

// in the [capture list], we cannot capture global variables, they are always visible and can be modifed in lambda
// a lambda expression is essentially a function, but it behaves like a variable, a special type of variable
// when we define a function, there's no semicolon ; at the end: `int f(int) {}`
// when we define a lambda expr(variable), there must be a semicolon ; at the end: `auto f = [](int){};`

// if the lambda expr is not definitive, we often use template U to refer to its general type, which means [U]nknown
// if the lambda expr must be saved, we will explicitly write its type std::function<T> (must #include <functional>)
// in other cases, we simply write its type as auto

// if a function returns a lambda expr, we can write its return type as decltype(auto) (in C++14 only)
// `auto` asks the compiler to infer the type of a variable/argument for us
// `decltype(auto)` asks the compiler to infer the return type of a function for us

https://www.cnblogs.com/jimodetiantang/p/9016826.html
https://docs.microsoft.com/zh-cn/cpp/cpp/lambda-expressions-in-cpp?view=vs-2019


/* uniform or brace initialization {} */

// uniform initialization {} is a new syntax in C++11 for fast and simple initialization
// read this: https://stackoverflow.com/questions/24953658/what-are-the-differences-between-c-like-constructor-and-uniform-initialization

int arr[] = {1, 2, 3, 4};  // initialize an array
int arr[] {1, 2, 3, 4};  // = is optional
vector<int> v = {1, 2, 3, 4};  // initialize a vector
vector<int> v {1, 2, 3, 4};  // = is optional
Point p[3] {{1,2}, {3,4}, {5,6}};  // initialize an array of 3 points (1,2), (3,4) and (5,6). (nested brace initialization)

vector<int> v(100); // creates a 100-element vector
vector<int> v{100}; // creates a 1-element vector, holding the value 100.

// when uniform initialization {} is used with auto, that creates a std::initializer_list
// in this case, if you don't want auto to be inferred as std::initializer_list, don't use brace initialization {}
auto var = {1, 2};  // creates a std::initializer_list, with var as its identifier


https://stackoverflow.com/questions/6500313/why-should-c-programmers-minimize-use-of-new

/*
  refresh
*/

// modern alternative to #ifndef / #define / #endif
#pragma once

while (std::cin >> word) {  // condition is true only if cin stream is valid (no failbit, badbit, eof...)
    ...
}

while (std::cin >> v1 >> v2) {
    ...
}

string line;
while (getline(std::cin, line)) {  // read until EOF, \n will be lost
    ...
}

line.empty()  // true of false
string::size_type n = line.size();
line[0]
line1 = line2
line1 == line2
line1 + line2  // also !=, <, <=, >, and >=

while (cin >> word, !cin.eof()) {  // comma operator "," returns the rightmost expression as the result
    if (cin.bad()) {
        throw runtime_error("IO stream corrupted");
    }
    if (cin.fail()) {
        cerr << "bad data, try again";
        cin.clear(istream::failbit);
        continue;
    }
    ... // process word
}

istream::iostate old_state = cin.rdstate();  // remember current state of cin
cin.clear();
...  // process input
cin.clear(old_state); // restore cin to old state

stream.setstate(ifstream::badbit | ifstream::failbit);  // set multiple bits at once using bitwise OR operation |

// 3 ways to flush an output stream (besides, whenever "cin >> value" executes, cout is automatically flushed because they are tied by default)
cout << "Hello " << "world!" << flush;  // flushes the buffer; adds no data
cout << "Hello " << "world!" << ends;   // inserts a \0, then flushes the buffer
cout << "Hello " << "world!" << endl;   // inserts a \n, then flushes the buffer

// it's a good habit to always flush after each line of output
// otherwise the output can mislead you as to where the program crashed (on which line)
cout << "Hello " << "world!" << "\n";   // this will NOT flush!

// to flush after every << operation (rarely used)
cout << unitbuf << "first" << " second" << " third" << ... << nounitbuf;  // is equivalent to
cout << "first" << flush << " second" << flush << " third" << flush << ... << flush;

#include <fstream>
ifstream infile;
infile.open("foo.in"); // open file named "foo.in" in the current directory, bind it to infile
if (!infile) {
    cerr << "error: unable to open input file: " << "foo.in" << endl;
    return -1;
}

ofstream outfile;
outfile.open("bar.out"); // open file named "bar.out" in the current directory, bind it to outfile
if (!outfile) {
    cerr << "error: unable to open output file: " << "bar.out" << endl;
    return -2;
}

while (getline(infile, line)) {  // now we can use infile and outfile as if they are cin and cout
    ...
    outfile << line << endl;
}

infile.close();  // must close file stream after usage
infile.open("anotherFile.in");  // after close, can rebind the stream object to another file

// in C++, if you encounter some C functions which require C-string (char* or const char*) as parameter, use c_str()
// c_str() takes in a std::string and converts it to a const char* C-string
std::string myStr = "Hello world!";
some_c_func(myStr.c_str());

ifstream input("foo.in".c_str());  // create a file stream + open + bind in one line
ofstream output("bar.out".c_str());

// file open modes
ofstream outfile("file1");  // by default truncates file named "file1"
ofstream outfile("file1", ofstream::out | ofstream::trunc);  // same as above
ofstream outfile("file2", ofstream::app);  // append mode
fstream file("foobar", fstream::in | fstream::out);  // a fstream file is opened for both read and write (by default)

#include <sstream>
string line, word;
while (getline(cin, line)) {
    istringstream stream(line);  // bind line to a string stream for further processing
    while (stream >> word) {
        process(word);
    }
}

// example: process a sequence of files whose names are given in a vector
vector<string>::const_iterator it = files.begin();

while (it != files.end()) {
    ifstream input(it->c_str());  // "input" is a local variable to the while loop, it gets cleaned in each new iteration
    if (!input) {
        break;
    }
    while (input >> word) {
        process(word);
    }
    it++;
}

ifstream input;  // "input" is a global variable to the while loop, must clean up manually after each iteration
while (it != files.end()) {
    ifstream input(it->c_str());
    if (!input) {
        break;
    }
    while (input >> word) {
        process(word);
    }
    input.close();
    input.clear();  // reset state (so that input.good() == true)
    it++;
}


#include <bitset>
using std::bitset;
bitset<32> bitvec;  // 32 bits, all zero

const m = 10;
int arr[m];  // ok

int n = 10;  // not const var
int arr[n];  // error: not const var

// reference vs pointer!!!
int x = 1024, y = 2048;
int *p1 = &x, *p2 = &y;
p1 = p2;  // now both p1, p2 points to y

int &r1 = x, &r2 = y;
r1 = r2;  // assign y to x, x has changed

int *ip[4];  // array of pointers to int
int (*ip)[4];  // pointer to an array of 4 ints, no practical use

++i;  // faster (requires few steps), when possible, use this
i++;  // slower (must save value first)

static_cast<int>(x);  // force convert
dynamic_cast<float>(x);
const_cast<char*>(ptr);  // add/remove constant attribute
reinterpret_cast<char*>(ptr);  // avoid usage, dangerous

// inline function should be declared, defined in .h header file
// inline function <-> static variable
inline int foo(int x) {
    ...
}

static  // only one copy, private to a single source file, not visible to others, not global
static within a class/struct  // only one copy across all class/struct instances
static within a function  // local static, keeps only one copy of the var no matter how many times the function gets called









// containers
#include <vector>
#include <list>
#include <deque>

// every container has the default construct without parameters to make an empty container
container<T> c;

vector<int> v;  // will call the default constructor, make an empty vector
list<int> lst;
deque<int> dq;

// create a container c which is a copy of c2
container c(c2);

vector<int> v1;
vector<int> v2(v1);   // ok
vector<char> v3(v1);  // error, type does not match
list<int> l1;
list<int> l2(l1);
deque<int> d1;
deque<int> d2(d1);

// create a container c whose elements are copies within iterators (iter_begin, iter_end)
container c(iter_begin, iter_end);

vector<int> v;
list<string> l(v.begin(), v.end());  // ok as long as the element type is compatible, even if from a different container type

vector<string>::iterator mid = v.begin() + v.size()/2;  // midpoint
deque<string> front(v.begin(), mid);  // elements up to but not including *mid
deque<string> back(mid, v.end());     // elements *mid through end of v

char* words[] = {"stately", "plump", "buck", "mulligan"};
size_t n = sizeof(words) / sizeof(char*);  // calculate how many elements in words
list<string> words2(words, words + n);  // "words" and "words + n" are pointers, pointers are iterators
                                        // note that "words + n" just bypassed the last pointer in words[], so it's equivalent to v.end()

// create a container c with n elements of value v, for sequential container only
container c(n, v);
container c(n);  // if v is not given, this will create a container c with n elements of default initialized value

const list<int>::size_type n = 64;
list<string> l(n, "eh?");  // 64 strings, each is "eh?"
list<int> l(n);            // 64 elements, each initialized to 0 by default
vector<string> v(n);       // 64 elements, each initialized to empty string
deque<Timer> d(n);         // 64 elements, each initialized to an instance created by the default constructor of Timer Class
                           // when a class is used as the element type, assignment and copy operation must be allowed within the class

vector< vector<int> > v(n);  // container can be nested, note the spaces, otherwise >> will be treated as shift operator

// iterator
container<T>::iterator beg = v.begin();  // points to the first element
container<T>::iterator end = v.end();    // points to the byte after the last element
// reverse iterator
container<T>::iterator rbeg = v.rbegin();  // points to the last element
container<T>::iterator rend = v.rend();    // points to the byte before the first element

container<T>::const_iterator  // const iterator or reverse iterator

vector<int>::iterator last = v.end();  // NEVER store the end iterator in a variable, which can easily be invalid

// container operations
c.push_back(element);   // append to the end
c.push_front(element);  // insert to the front (existing elements will shift right), only supported by list and deque
c.insert(iter, v);      // insert a value v before the element pointed by iter, return the iterator pointing to v
c.insert(iter, n, v);   // insert n elements of value v before the element pointed by iter, return void
c.insert(iter, beg, end);  // insert all elements in the iterator range (beg, end) before the element pointed by iter, return void

c.insert(c.begin(), element);  // equivalent to push_front()
c.insert(c.end(), element);    // equivalent to push_back()
vec.insert(vec.begin(), element);  // vector does not have push_front(), but this will do the same

    // c.insert() is flexible, but it's an expensive operation, except c.insert(c.end(), element) which is the same as push_back

c.size();      // return the number of elements in the container, which has type c::size_type
c.max_size();  // maximum capacity, c::size_type
c.empty();     // check if size == 0, return true/false
c.resize(n);   // resize container. if n < c.size(), the remaining elements will be deleted
c.resize(n,v); // newly added elements (if any) will have value v

c.front();     // return the first element in the container, c must not be empty
c.back();      // return the last element in the container, c must not be empty
list<int>::reference v1 = l.front();  // == *(l.begin())
list<int>::reference vn = l.back();   // == *(--l.end())

c[n];     // return the n-th element in the container, only supported by vector and deque, no boundary check
c.at(n);  // return the n-th element in the container, only supported by vector and deque, with boundary check (safer)

vector<int> v;            // empty vector
cout << v[0] << endl;     // run-time error
cout << v.at(0) << endl;  // throws out_of_range exception

c.erase(iter);      // delete the element pointed by iter
c.erase(beg, end);  // delete all elements within the iterator range (beg, end)
c.clear();          // clear the container (delete all elements)
c.pop_back();       // delete the last element
c.pop_front();      // delete the first element, only works with list and deque

c.erase(c.begin(), c.end());  // equivalent to c.clear()

// example: safely delete elements from a container
#include <algorithm>
string target("abc");
list<string>::iterator iter = find(l.begin(), l.end(), target);
if (iter != l.end()) {  // target found
    l.erase(iter);
}

c1 = c2;  // assign a container c2 to another container c1, all elements in c1 will be deleted and then copied from c2
c1.swap(c2);  // swap values

/*
  vector elements are stored in contiguous memory, insert() and erase() are expensive, accessing elements is fast
  list elements are not stored in contiguous memory, insert() and erase() are fast, accessing elements is expensive
  deque is double-ended, insert() and erase() are fast on both ends but slow in the middle, accessing elements is fast
  don't bother, just use vector
*/



// std::string
// string can be manipulated just like a container, it supports most of the container operations
https://blog.csdn.net/forever__1234/article/details/89647824



// vector
https://blog.csdn.net/forever__1234/article/details/89647760
https://en.cppreference.com/w/cpp/container
http://www.cplusplus.com/reference/stl/



// associative containers
https://blog.csdn.net/forever__1234/article/details/89647975
https://blog.csdn.net/forever__1234/article/details/89648029
https://en.cppreference.com/w/cpp/container
http://www.cplusplus.com/reference/stl/


// class

class Screen {
  public:
    typedef std::string::size_type index;  // a typedef inside a class is only local to this class
    double member_function() const;  // a const member function cannot mutate the class members (attributes)
    char get() const { return contents[cursor]; }  // functions defined inside a class are inline by default
    inline char get(index ht, index wd) const;  // functions defined outside, but explicitly declared as inline (inside)
                                                // functions defined outside can also be explicitly defined as inline outside
  private:
    index cursor;
};

class A;  // forward declaraton

class B {
    ...
};  // must end with a semicolon

class Screen {
    Screen& set(char c) {
        contents[cursor] = c;
        return *this;  // how to return a reference to the class itself
    }
};

class Screen {
  private:
    mutable size_t access_ctr;  // may change in a const member function
    index height;
  public:
    void Screen::do_display(std::ostream& os) const {  // a const function not supposed to mutate members
        ++access_ctr;  // but it can mutate a mutable member
        os << contents;
    }
    void dummy_fcn(index height) {  // bad practice, parameter name overlaps with member name, AVOID this!
        cursor = height * this->height;
    }
    void dummy_fcn(index new_height) {  // good practice, use a new parameter name
        cursor = new_height * height;  // if new_xxx is too long, we can use _ as the prefix, so _xxx such as _height
    }
};

// for safety, always use initializer's list to initialize members in constructor, don't initialize in constructor body {}
// if a member x is const or it does not have a constructor, initialize x inside constructor {} will error out

// the order that members get initialized is the order that they are declared in the class
// not the order that they are given in the initializer's list
class X {
    int i;  // order can be important if members' initialized value are dependent on each other
    int j;
    X(int val): j(val), i(j) { }  // run-time error: i is initialized before j
    X(int val): i(10), j(sqrt(i) + 3*i + 999) {}  // an initializer's list can have any complicated expression
};

// friend
http://c.biancheng.net/view/1489.html

// static in class
https://www.cnblogs.com/fuqia/p/8888938.html

// functor (function object), function adapter
https://blog.csdn.net/coolwriter/article/details/81533226

// class to other types conversion function
https://blog.csdn.net/FightFightFight/article/details/79513657
https://www.cnblogs.com/dishengAndziyu/p/10914348.html


// virtual function
https://blog.csdn.net/hackbuteer1/article/details/7558868
https://www.jianshu.com/p/d07e0ac0ba3c?from=singlemessage
virtual int function() {}     // virtual function
virtual int function() = 0；  // pure virtual function (no implementation, the class is abstract)
virtual int function() override {}  // a pure virtual function must be overriden in child class


// smart pointer
https://www.cnblogs.com/WindSun/p/11444429.html
https://www.cnblogs.com/wuyepeng/p/9741241.html
https://blog.csdn.net/flowing_wind/article/details/81301001

```