---
title: UU Compiler Semantic Analysis
date: 2026-12-16 0:02:00.000000000 +0100 CET
tags: [UUIT, Compiler]
categories: [UU Compiler]
math: true
---

## why need semantic analysis
Parser is context free. So the identifier declaration can't checked by parser.
## what do semantic analysis do
- check the identifier declaration
- identify declared only once
- argument number match
- Control-flow checks

## semantic processing
### syntax-directed translation
Can write the action in the part B of Bison (`{}`), to check the semantic after parsing.
## scope
### static scope(lexical scope)
depends only on physical structure program text.
check in the compile time.
e.g. C/C++, Java.
```
int main {
    int x = 0;
    {
        int x = 1; // different variable
    }
    x // 0
}
```
### dynamic scope
Check in the execution time. Will use the most recent use variable.
e.g. Lisp, SNOBOL, Perl. (Lisp has change to mostly static scope now)
```
f(x) = a * x;
g(y) = let integer a <- 2 in f(y);
```
- dynamic scope ruules  are usually encountered in interpreted languages
- usually not normally static type checking.
## challenges in Semantic Analysis
- reject the largest number incorrect programs
- accept the largest number of correct programs
- Do quickly

## symbol table
a table to find the nearest scope's variable
### spaghetti stack
It will have a table(stack), to store the symbol and the reference line, it will find the current scope(will have another stack push to store current scope var) and find the nearest scope variable.

### disambiguating Scopes
maintain a pointer in the second field

### multi-pass compiler
A multi-pass compiler processes the program more than once. For scope checking, the first pass can build the AST, the second can collect class declarations, and the third can check name references and other properties. Later passes use information gathered by earlier passes.

### multiple inheritance
In a derived class, name lookup may follow multiple inheritance paths. If exactly one matching name is found, the lookup succeeds. If multiple inherited paths provide the same name, the reference is ambiguous and needs disambiguation. If none is found, continue searching outside the class.

For example, if both `A` and `B` define `x`, then a class `C` inheriting from both cannot use `x` unambiguously without specifying which base class it means.

## Types
- statically type
  - check in compile time
- dynamically type
  - check in execution time
- Untyped 
  - no type checking, e.g. assembly language
  

### static checking
#### flow-of-control checks
the statements that control t
something like `break` and `continue` statement, check if it is in the loop or not. Or `goto`
#### Uniqueness checks
a language may dictate that in some contexts, an entity can be defined exactly once;
e.g. `case`
#### Name-related checks
Sometimes the same name must appear two or more times.
in Ada a loop or block can have a name that must then appear both at the beginning and at the end.
### type checking
```
int a = 1;
float b = 1.0;
b = b + 42 + a;
```
it need to check the result of the expression is type compatible with the variable on the left side of the assignment statement.

### type equivalence
#### name equivalence
if two types have the same name, they are equivalent.
#### structural equivalence
if they form by applying same constructor, they are equivalent.
```pascal
type nextptr = ^node;
     prevptr = ^node;
var a: nextptr;
    b: prevptr;
```
a, b are equivalent in structural equivalence, but not in name equivalence.

But it has some problem like if define the km and miles, you don't want to add them together, but if they are structural equivalence, it may cause the problem.

## compile-time representation of types
there are some approaches 
### type graphs
One approach.

- Basic types can have predefined “internal values.
- Named types can be represented using a pointer into a hash table.
- Composite type expressions: the node for f(T1,…,Tn) contains a value representing the type constructor f,and pointers to the nodes for the type expressions T1,…,Tn.

### type encodings
basic types use a predefined encoding of lower-order bits.
|BASIC TYPE|ENCODING|
|---|---|
|boolean|0000|
|char|0001|
|integer|0010|

|TYPE EXPRESSION|ENCODING|
|---|---|
|char|00 00 00 0001|
|array(char)|00 00 01 0001|
|ptr(array(char))|00 10 01 0001|
|ptr(ptr(array(char)))|10 10 01 0001|
It is simple and efficient, and easy to compare two types. (and if the pointer is too many ptr(ptr...), compiler will cause error.)
But it can't have named types, and can't have recursive types.
### type Inference
type checking is just check it is correct.

Type inference is to filling in missing type information.
#### rules for type inference
- If Hypothesis is true, then Conclusion is true.
- If E1 and E 2 have certain types, then E3 has a certain type.
$e_1:int \text{\textasciicircum} e_2: int \Rightarrow e_1 + e_2: int$

### type soundness
$\vdash$ means “it is provable that"
$\vdash e: T$, then e evaluate to a value of type T.  
  
We only want sound rules, but some rules is better than others  
$\frac{\text{i is an integer}}{\vdash i: \mathrm{number}}$
## runtime environment
The code area holds object code; the static area holds data with fixed addresses, such as globals. The stack holds an activation record for each active procedure, while the heap holds dynamically allocated data that may outlive the procedure that created it.
