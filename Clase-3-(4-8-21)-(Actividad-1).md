# Introduction to pointers in C/C++

## Creation of variables

When a variable is created, it is assigned cells of memory. The amount of cells depends on the data type: 
* int: 4 bytes
* char: 1 byte
* float: 4 bytes
* ...
When the variable is initialized it writes the value in the respective memory cells.

## Pointers

Pointers are variables that store address of another variable.
Using operators, you can get the data stored in the pointer (which is an address).

To **create a pointer** you have to specify the data of type of the variables which address you want to store.

For example. If you create a variable "a" and it is stored in the cell 204, and create a pointer "P" that is stored in cell 64 you will get the following behavior:

`int a; //variable`

`int *P;  //pointer`

`p = &a;`

`a = 5;`

`print P` //204

`print &a` //204

`print &P` //64

`print *P` //5 dereferencing

`*p = 8` //operating by reference

`print a //8`

# Working with pointers

## Pointer arithmetic

If  a pointer p if referencing an integer at 2002, p+1 will reference an integer at 2006, because an integer takes 4 bytes. The bytes skipped on the pointer increment will depend on the data type.

## Pointer types, void pointer, pointer arithmetic

Why strong types

why not some generic type?

The size and construction of different data types are different. This affects the operations performed on the pointers of the different data types. 

`int *p`

`p = %a`

`print p //200`

`print *p //look at 4 bytes starting at 200`

### Void pointers

These are pointers that are not mapped to an specific data type. They can not store data that is not an address. 

## Pointer to pointer

Pointers can point to pointers. They are declared in the following way:

`int x = 5;`

`int* p;`

`p = &x;`

`int** q;`

`q = &p;`

`int*** r = &q`

## Pointers as function arguments - call by reference

The memory allocated to an application is divided in the Heap, Stack, Static/Global and the Code.

Global variables can be accessed and modified anywhere in the program.

In the Stack, the local variables are located. These can only be accessed by the function that it was created from.

`#include<stdio.h>`
`void Increment(int* p){`
    `*p = *p+1;`
    `printf("Address of variable a in increment = %d\n", p);`
`}`
`int main() {`
    `int a;`
    `a = 10;`
    `printf("a = %d\n", a);`
    `Increment(&a);`
    `printf("The address of the variable in main is = %d\n", &a);`
    `printf("a = %d\n", a);`
`}`

## Pointers and arrays

when you declare an array, the program assigns continues memory cells, with size depending on the data type and the amount of elements for the array. This continuity makes it useful to use pointer arithmetic to operate with the values in the array. 

If you declare an array called A, you can access the elements inside it in the following way:
* **Address**: &A[ i ] or (A+i)
* **Value**: A[ i ] or *(A+i)

## Arrays as function arguments

When an array is passed as an argument for a function, the compiler interprets it and creates a pointer to the first element of the array. They are always passed by reference to a function. So if you pass an array with 5 elements to a function and inside the function try to loop through it, you can not know the size of the array, because you just have a pointer to the first element. To loop through the array inside the called function, you need to pass the size of the array as an argument too. 

## Character arrays and pointers

A **String** is a group or an array of characters

* How to store Strings
  * Size of array >= number of characters in string +1. the extra byte is to store a limiter character
  * **rule** A string in C has to be null terminated ("\0")
* Arrays are always passed to function by reference

## Pointers and dynamic memory

Any application's memory can be divided in 4 sections:

* **Heap**
  * 
* **Stack**
  * Function calls
  * Local variables
* **Static/Global**
  * global
* **Code**
  * Instructions