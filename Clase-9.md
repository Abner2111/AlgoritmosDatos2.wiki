# Análisis de algoritmos

## Qué es un algoritnmo?

It is a finite set of precise instructions performing a computation or for solving a problem

* An algorithm is "a well-ordered collection of unambiguous and effectively computable operations that when excecuted produces a result and halts in a finite amount of time"

* A tool for solving a well-specified computational prible, for examble, sorting a list

* Described in three parts: input, process and output

## how to represent an algorithm?

* Pseudocode

* Natural language

* Formal definition

* Flow charts

## Characteristics of an Algorithm

* Precise (deterministic): and with a clear sequence of steps. Running an algorithm several times with the same input if should generate the same output

* Finiteness: Terminate after a finite number of steps

* Input/Output: must receive zero or more inputs and produce at least one output

* Must be unambiguous: every step must be clear and have only one meaning

* Effective: each operation must be basic and do what it is supposed to do in a finite time

## Effectiveness vs Efficiency

* Effectiveness is about doing the right task, completeing activities and achieving goals

* Efficiency is about doinng things in an **optimal way**, for example doing it the fastest or in the least expensive way.

* Algorithms efficiency is the propertty of an algorigthm that indicates its **comsumption of computational resources** such as CPU Time and Memory/Disk usage. 

## Algorithm Efficiency

* Transmission speed
* Temporary disk usage
* Long-ter

## Factors affecting run time of a program

* Computer System (CPU, Memory, Disk)

* Compiler

* Programing Language

* Operating System

* Developer

* Size of input

* Current applications running on the computer

## How to measure Algorithm Efficiency

### Empirical Analysys

It is the act of running a cocmputer program, a set of programs, or other operations, in order to assess the relative performance of an object, normally by running a number of  standard tests and trials against it. Also known as benchmark.

### Theoretical Analysys

It is an important part of computational complexity theory, which provides theoretical estimation for the required resources of an algorithm to solve a specific computational problem

## Theorethical algorithm analysis

* It is the process of finding the computational complexity of algorithms: the amount of time, storage, or other reosurces needed to execute them

* Involves a derermining a function that relates the lenght of an algorithm´s input to the number of st

## Why analyze algorithms?

* To discover the characteristics of an algorithm in order to evaluate its suitability for various applications

* Compare an algo with other algos for the same applications

## **Approaches for theorethical algorithm analysys**


## Complexity as a function of the input

### Elementary instructions

* Instructions that **always** takes the same time and this time is independent of the input size

* We don´t care about how many cycles the instructions needs to be executed

* T is a variable which depends on the architecture and hardware, T denotes the time requiered to execute the instruction

### Instruction/Step Count

Count the number of times each elementary instruction is executed. May be tedious to calculate the entire function. 

* To calculate the average case, one needs to consider any possible input and the probability to appear

* This is not ussualy calculated. It is not very straightforward and sometimes very hard

* For example, to estimate average case for linear search in an unsorted list, let´s assume that the probability to find an element k in an array of n size is distributed uniformly, meaning each the probabilit to fin it is 1/n

* So, the number of comparisons, we have to do to find a value is: 

* Sometimes it is very hard to find

### **Asymptotic Behavior**

Instead of looking for an accurate function, just focus on the growth rate of the algorighm

Under this approach there are several notation

### Asymptotic Behavior: Big O

It indicates the upper bound of the execution time of an algorithm

Be T(n) a funciton of the input n, T(n) is O(G(n)) if the is a n0 and a constant c that for all n>=n0 T(n) z cg(n)

### Asymptomatic Behavior: Big Omega

It indicates the lower bound of the execution time of an algorithm




