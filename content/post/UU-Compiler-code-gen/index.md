---
title: UU Compiler Code Generation
date: 2026-12-16 0:03:00.000000000 +0100 CET
tags: [UUIT, Compiler]
categories: [UU Compiler]
math: true
---

## memory
in tradition, low address will be placed on the top, and the code segment will be placed on the low address.
## assumptions about flow of control
Execution proceeds through program points in a well-defined order. A procedure call is assumed to eventually return to the point immediately after the call.

## passing value
call by reference, call by value,
call by name,
call by value return...
## Activation
an invocation of procedure P is an activation of P.
### lifetime of activation
- all steps to execute the P
- all step P calls
### life time of variable
- the portion of execution in x defined
### Activation Trees
The tree of function calls
```
    main
    /  \
  g()  f(42)
        |
        g()
```
## Activation Record(AR/stack frame)
If procedure F call G, then G's AR contains info about F and G.

G's AR contains:
- G's return value(by F)
- Actual parameters of G(by F)
- space for local variables of G

|result|
|---|
|argument|
|control link|
|return address|

### storage allocation strategies for AR
#### static allocation(Fortran 77)
store all data objects in compiler time, but it can't support dynamic structures and recursion is restricted.
#### stack allocation(C, Pascal)
- storage organized as a stack

### heap 
If heap and stack is too close, then the garbage collector will start working, if there is nothing to collect, then the program will add more pages.


### alignment
32 bit or 64 bit alignment is most common.
it need padding to make sure the data is aligned to the boundary of 4 or 8 bytes.

## stack machine
- simple evaluation mode
- No variable or register
- A stack of values for intermediate results
e.g. (7 + 5)
```
push 7
push 5
add
```

another type is register machine, but since need to handle register, so is more complex.

compiler want to generate correctness and efficient code. So simpler way can help the correctness easier.

Java bytecode is a stack machine

### optimization
keep the top of the stack in a dedicated register (called the "accumulator"),so that the top of the stack can be accessed quickly.

#### Invariant
the result of computing an expression is always placed in the accumulator.

#### example with accumulator
7 + 5
```
acc = 7
push acc

acc = 5

add acc <- acc, top_of_stack
pop
```
3 + (7 + 5)
```
acc = 3
push acc
acc = 7
push acc
acc = 5
add acc <- acc, top_of_stack
pop
add acc <- acc, top_of_stack
pop
```
### MIPS
use \$a0, \$sp (\$sp + 4), \$t1, \$fp

and instruction `lw`(load word) and `sw`(store word),  `addiu`(add immediate), `li`(load immediate)

and `add`, `sub`, `beq`, `j`, `jal`, `jr` ... for the operation / if else / function

```
li $a0, 7
sw $a0, 0($sp)
addiu $sp, $sp, -4
li $a0, 5
lw $t1, 4($sp)
add $a0, $a0, $t1
addiu $sp, $sp, 4
```
cgen(en) = `li \$a0, 0($sp)`

```

sw $fp 0($sp)
addiu $sp $sp -4
cgen(en)
sw $a0 0($sp)
addiu $sp $sp -4
…
cgen(e1)
sw $a0 0($sp)
addiu $sp $sp -4
jal f_entry
```
|AR|
|---|
|temp NS(e)|
|...|
|temp 1|
|AR|
|temporary|

temporary is used to store the value evaluated by the expression 

storing / loading temporary requires lw, sw and \$sp

## optimization temporary
change to static allocation to reduce the lines of machine code. and also faster the execution.

cgen(e1 + e2)
```
cgen(e1)
sw $a0 0($sp)
addiu $sp $sp -4
cgen(e2)
lw $t1 4($sp)
add $a0 $a0 $t1
addiu $sp $sp 4
```
cgen(e1 + e2, ns)
```
cgen(e1, ns)
sw $a0 ns($sp)
cgen(e2m, ns + 4)
lw $t1 ns($sp)
add $a0 $a0 $t1
```

### number of stack slots
let NS(e) = # of slots need to evaluate e, since the slots can reused for the other expression, so the number of slots is the maximum number of slots needed to evaluate e.
Since it can reuse, so image run them sequentially, (thats why +1, +2... not all are + n)

since the the N(e1 + e2) = need at least one slot hold for e1, then the e2 part is NS(e2) + 1
- NS(const) = 0
- NS(e1 + e2) = max(NS(e1), NS(e2) + 1)
- NS(if e1 then e2 else e3) = max(NS(e1), NS(e2), NS(e3))
- NS(if e1 == e2 then e3 else e4) = max(NS(e1), NS(e2) + 1, NS(e3), NS(e4))
- NS(f(e1, e2, ..., en)) = max(NS(e1), NS(e2) + 1, ..., NS(en) + (n - 1), n)


## calling sequence
### calling sequence and return sequence
- calling sequence
  - allocate AR (caller)
  - load actual parameters (caller)
  - save machine state (caller)
  - transfer control to callee (caller)
  - save registers (callee)
- return sequence
  - deallocate AR 
  - set return value (callee)
  - restore machine state (callee)
  - branches to return address (callee)
### division between caller and callee
If a procedure has many call sites, the caller's part of the calling sequence is repeated at each call site, while the callee's part appears once in the procedure body. Putting more work in the callee can reduce code size; putting more in the caller may allow call-specific optimization.

### registers
- `g0`~`g7` global registers
- `o0`~`o7` output registers
- `l0`~`l7` local registers
- `i0`~`i7` input registers
# parameter passing will have questions in exam
## parameter passing 
the order of parameter passing is important, since some of them have side effect so it need to define the order. (`f(++x, x)`)
### call-by-value
C 
### call-by-reference
C++ that has `&` type args use call by reference.
Pascal can use `var` to pass by reference.
### call-by-value-result
in Ada, it use this, and the return order is also important, since it will overwrite the value of the variable when return.

(use C code to demo):
```
call(int x, int y) {
  x = x + 1;
  y = y + 1;
  printf("%d %d", x, y);
}

main() {
  int a = 1;
  printf("%d", a);
  call(a, a);
  printf("%d", a);
}
// 1 2 2 2
```
### java
using objects will pass by reference, but using other types will pass by value. (call-by-value with pointer but no pointer syntax)

### call by name
Haskell.
pass the unevaluated argument expression (text, and also pass the "pointer" of the used identifier).

For pure functional programming, it is make sense since the lazy evaluation.

```
call (int closure y) {
  print(y);
  print(y);
}
main()
{
  int x = 1;
  print(x);
  call([[x = x +1]]);
  print(x);
}
// 1 2 3 3
```
### implement
in 80's, C parameters like:
```
int foo(a, b)
int x, y;
{
  return x + y;
}
```
## Intermediate language
Each front-end translates its source language into a shared intermediate representation (IR); each back-end translates that IR into code for a target machine. This avoids building a separate compiler for every source-language/target-machine pair. Most optimizations can be performed on the IR before machine code is emitted.

An AST is machine-independent but often too high-level for optimization. Assembly exposes optimization opportunities but is machine-dependent. IR provides a machine-independent place to perform many optimizations.

### levels

#### High-level Intermediate representation

- close to the source language, with constructs such as structs and arrays
- easy to generate from source, but optimizations may be less straightforward

#### Medium-level Intermediate representation

- aims to be independent of both source language and target machine
- e.g. Java bytecode, Microsoft CIL, LLVM IR

#### Low-level Intermediate representation

- close to target-machine instructions, so machine code is easier to generate
- e.g. GCC RTL, three-address code

Many intermediate languages resemble high-level assembly: they use register names without a fixed register limit, assembly-like control flow, and some higher-level operations.

### design issues of Intermediate Code

- operations must be rich enough to express source-language constructs
- machine-specific operations make retargeting harder
- a small operation set makes retargeting easier, but can require long instruction sequences

### three-address Intermediate Code

An instruction has the form `x := y op z`, where `y` and `z` are temporaries or constants. A fresh temporary can hold each subexpression; for example, `x + y * z` becomes:

```
t1 := y * z
t2 := x + t1
```

`if (x + 2 > 3 * (y - 1) + 42) then z := 0`

```
t1 := x + 2
t2 := y - 1
t3 := 3 * t2
t4 := t3 + 42
if t1 =< t4 goto L
z := 0
L:
```
`igen(e, t)` generates code that places the value of expression `e` in temporary `t`. For `e1 + e2`, use fresh temporaries `t1` and `t2`:

```
igen(e1, t1)
igen(e2, t2)
t := t1 + t2
```

Unlimited IR temporaries simplify code generation. Translating IR instructions to machine code is then roughly a macro-expansion process; for example, `x := y + z` becomes loads for `y` and `z`, an add instruction, and a store for `x`.

### basic blocks
maximal sequence of instructions with 
- no labels except at the beginning
- no jumps except at the end
```
L:
  t := 2 * x
  w := t + x
  if w > 0 goto L
```
we can local optimization on line 3 to `w := 3 * x` sine in here, `x` didn't change in the block. But can't delete the line 2 since `t` may used in the other block.(if sure that `t` is not used in the other block, then can delete it(global optimization))

#### leader
A leader is the first instruction of a basic block: the first instruction of a function, a branch target, or the instruction immediately after a branch. A basic block runs from its leader up to, but not including, the next leader (or the end of the function).

#### Control Flow Graph(also CFG)
- basic blocks as nodes
- edge of graph of block that can be executed after the block
## optimization
- execution time
- code size
- network message sent
- power consumption

anf return value and observable behavior must same

most of compiler do local, many to global, few to inter-procedural optimization.
### local optimization
apply to a basic block in isolation
#### algebraic simplification
some `* 1` or `+ 0` can be removed, and some `* 2` can be replaced by `<< 1`, some `x ** 2` can replaced by `x * x`
#### constant folding
for some `x = 2 + 3`, can be replaced by `x = 5`, and some `if 42 < 17 goto L` can be removed.

This can appear in some case of macro, and some debug macro to run a debug message.
#### Single Assignment form
```
x := y * z 
w := y * z

// can be replaced by
x := y * z
w := x
```
SSA(static Single Assignment) form
#### copy propagation
if `w := x` then the subsequent use of `w` can be replaced by `x`. or some `x := 3` then the subsequent use of `x` can be replaced by `3`.

this didn't make code faster, but may can apply other optimization after this.
#### dead code elimination
if a variable is assigned but never used, then the assignment can be removed.


### global optimization
apply to a **control flow graph**(function body) in isolation
#### correctness
If we want to constant propagate `x` to `k`.
For all path of use of `x`, the last assignment of `x` should be `x=k`

But it is hard since it is not trivial, and all path include loops and branches.
It requires **global analysis**
#### global analysis
Finds property P at a particular point in execution.
prove P at any point require entire function body.

Prove P is typically undecidable, and is OK to conservative, 
if it requires P to be true, we want analysis tells 
- P is true
- don't know
For correctness, say "don't know" is OK, but we want it says as rare as possible.

Global dataflow analysis computes information across the whole control-flow graph. Global constant propagation uses this information to replace a variable with a constant only when that value holds on every path reaching the use.
#### global constant propagation
| # | This statement never executes|
| --- | --- |
| $c_i$ | knowing the value of variable |
| \* | don't know (include loss the info) |

90% + of time the analysis is go forward.

The analysis of a (complicated) program can be expressed as a combination of simple rules relating the change in information between adjacent statements.

the idea is push or transfer the information

$C_{in}(x,s)$ = value of x before state s
$C_{out}(x,s)$ = value of x after s
##### Transfer Functions
Define a transfer function that transfers information from one statement to another.
In the following rules, let statement s have as immediate predecessors statements $p_1$,…,$p_n$
- rule 1:
  - If $C_{out}(x,p_i) = *$ then $C_{in}(x,s) = *$
- rule 2:
  - If $C_{out}(x,p_i) = c$ and $C_{out}(x,p_j) = d$ that $c \neq d$ then $C_{in}(x,s) = *$
- rule 3:
  - If $C_{out}(x,p_i) = c$ or $C_{out}(x,p_i) = \#$ for all i, then $C_{in}(x,s) = c$
  - help solve some loop problem
- rule 4:
  - If $C_{out}(x,p_i) = \#$ for all i, then $C_{in}(x,s) = \#$
- rule 5(out of the statement)
  - $C_{out}(x,s) = \#$ if $C_{in}(x,s) = \#$ and s does not assign to x
- rule 6(out of the statement)
  - $C_{out}(x,s) = c$ if assign `x := c`
- rule 7(out of the statement)
  - $C_{out}(x,s) = *$ if assign `x := f()` and `f()` is out of the analysis scope
- rule 8(out of the statement)
  - $C_{out}(x,s) = *$ if assign `x := y` and $C_{in}(y,s) = *$

For every entry s to the function, set $C_{in}(x, s) = *$

Set $C_{in}(x, s) = *$ and $C_{out}(x, s) = \#$ everywhere else

###### ordering 
use Lattice

\* is the greatest value, # is the least value, and all c is in between.
Let lub be the least-upper bound in this ordering.


Rules 1-4 can be written using lub:
$C_{in}(x, s) = \operatorname{lub}\{C_{out}(x,p) \mid p \text{ is a predecessor of } s\}$

This is linear algorithm
##### liveness analysis(important)
after constant propagation, then can remove the variable.
#### global register allocation
that compiler can help help a lot in global register allocation.
- algorithm 1
<!-- - exam will appear -->
  - from bottom up, remove the result and add the operand
    - e.g. `x := y + z` , after execute the live set is {w, x}, then remove x and add y, z we get before te execute the live set is {w, y, z}
- register interference graph (RIG)
  - create one node for each temporary variable; connect two nodes if they are live at the same program point
  - connected variables cannot share a register, so register assignment becomes a graph-coloring problem
  - e.g. live set {x, y, z} gives edges x-y, y-z, and z-x
  - but graph coloring is NP-hard, so use heuristic to solve it, and also can't have enough register.
  - use a stack to color each node, and can find a $O(n^2)$ and run in polimonual time
    - but may can't find the solution or not the best answer
  - spilling
    - if register isn't enough, we need to add instruction to store the register.
      - include only because the algorithm we use can't find.
    - and will need to eliminate the variable in liveness set, (store: add set to the live set)
    - after that, the RIG will change to a less edge graph
    - we can have two way to spill
      - spill the variable that has the most edge in RIG
      - spill the variable few definitions and uses (least load/store instruction)
      - avoid spilling in inner loops
  - precolored nodes
    - stack pointer, frame pointer, first N arguments
    - can't spilling these nodes and need to put in particular register
    - but can use them when it isn't live
#### cache manage
there is not so much compiler can do, most of them are on the programmer side.
But compiler can do some thing.

This is a terrible cache performance code
```c
for (i = 0; i < 10; i++) {
  for (j = 0; j < 10000000; j++) {
      a[j] = b[j];
    }
  }
```
the compiler can do loop interchange to improve the cache performance
```c
for (j = 0; j < 10000000; j++) {
  for (i = 0; i < 10; i++) {
      a[j] = b[j];
    }
  }
```

### inter-procedural optimization
apply across function/procedure boundaries

use backward global analysis to find the dead code
### cost of optimization
Reasons not to use the fanciest optimizations:
- some are hard to implement
- some increase compilation time
- some are hard to implement completely correctly

The goal is useful improvement at a reasonable cost.
### peephole optimization
replace of some faster instruction sequence with a slower one.
`addiu $a $b 0` can be replaced by `move $a $b`,
`move $a $a` can be removed


<!-- ### friday will have exam information discussion(like have note or not) -->


<!-- 2 grammar
2 
regis
lex

a4 hand written note (for some easy ) -->
