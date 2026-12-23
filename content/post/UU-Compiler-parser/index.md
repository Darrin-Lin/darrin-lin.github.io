---
title: UU Compiler Parsing
date: 2026-12-16 0:01:00.000000000 +0100 CET
tags: [UUIT, Compiler]
categories: [UU Compiler]
math: true
---

## can't use finite automata
since there has "(" ")" and finite automata has limited memory, so it can't handle the nested parentheses. And many languages isn't regular.

## parser v.s. lexer
| phase | input | output |
|-------|-------|--------|
| lexer | sequence of characters | sequence of tokens |
| parser | sequence of tokens | parse tree |

## CFG(Context-Free Grammar)
```
E -> E + E | E * E | ( E ) | id
```
by using CFG, we can handle the nested parentheses. And many languages are context-free.
### left-most derivation

start from the left-most non-terminal
e.g.
```
E 
=> E + E 
=> E * E + E 
=> int * E + E
=> int * int + E
=> int * int + int
```

also can use right-most derivation.
e.g.
```
E
=> E + E
=> E + int
=> E * E + int
=> int * E + int
=> int * int + int
```
### ambiguity
it can be
```
E
=> E + E
=> E * E + E
=> int * E + E
=> int * int + E
=> int * int + int
```
or 
```
E
=> E * E
=> E * E + E
=> int * E + E
=> int * int + E
=> int * int + int
```
The ambiguous is bad but common in programming languages.
#### solution 1 rewrite
add new non-terminal to rewrite the grammar
```
E -> T + E | T
T -> int * T | int | ( E )
```
and we can add priority to it

#### dangling else
```
if A then if B then C else D
```
it has two parse trees
```
       if 
     /  |  \
    A   if  D
       /  \
      B    C
```
```
        if
      /    \
     A      if
           / | \
          B  C  D
```
we can fix by `else` should match the closest unmatched `then`
```
S -> MIF /* All then are matched  */
  -> UIF /* some then is unmatched */
MIF -> if E then MIF else MIF | OTHER
UIF -> if E then S | if E then MIF else UIF
```
#### real world ambiguity
In general, impossible to convert automatically an ambiguous grammar to an unambiguous one.
Used with care, ambiguity can simplify the grammar

#### associativity declaration
in practice the problem will be easier.
So some problem like `E + E + E` (it didn't effect but if it is `/` it will effect) can be solved by associativity declaration.
```
%left +
```
Then it will be parsed as left associative. (`int + int + E` -> `int + int + int`)

## error handling
### panic mode
like Yacc add a terminal symbol to 
```
E -> int | E + E | ( E ) | error int | (error)
```
### error recovery
Panic-mode recovery

in past since compile is very slow so if we have an error and stop, it waste a lot of time and also may have another syntax error. 

but now we can use in IDE to solve the problem.


## abstract syntax tree (AST)
### syntax-directed translation
compiler usually handle this
### constructing parse tree
define a synthesized attribute ast.\
we assume the int.lexval is the value of the integer lexeme.
```
E → int { E.ast = mkleaf(int.lexval) }
   | E1 + E2 { E.ast = mkplus(E1.ast, E2.ast) }
   | ( E1 ) { E.ast = E1.ast }
```
so the bottom up evaluation will be
```
int5 ‘+’ ‘(’ int2 ‘+’ int3 ‘)’
E.ast = mkplus(mkleaf(5),
         mkplus(mkleaf(2), mkleaf(3)))
```
## top down parsing
### left recursion
```
A -> A alpha | beta
```
### LL(1) parsing
- L: scan the input from left to right
- L: produce a leftmost derivation
- 1: use one lookahead symbol to make parsing decision'
it can't handle left recursion and ambiguity. So we need to rewrite the grammar to remove left recursion and ambiguity.
#### FIRST and FOLLOW
- FIRST(α) = { a | α =>* aβ } ∪ { ε if α =>* ε }
  - the first set of the α will changing to.
- FOLLOW(A) = { a | S =>* αAaβ } ∪ { `$` if S =>* αA }
  - the set that after changing that will follow the A. (`$` is the end of input)
e.g.
```
E -> T X
T -> int | ( E )
X -> + T X | ε

FIRST(E) = { int, ( }
FIRST(T) = { int, ( }
FIRST(X) = { +, ε }
FOLLOW(E) = { $, ) }
FOLLOW(T) = { +, $, ) }
```

in case S -> 0 | 1SB, A -> SA | ε, B -> 2S3 | A3.


The FIRST(A) didn't have 3 since it didn't generate 3, but the FOLLOW(A) have 3 since it can be followed by 3. (A -> ε, B -> A 3)
FIRST (S) = {0, 1}, FOLLOW(S) = {`$`, 3, 0, 1, 2}\
FIRST (A) = {ε, 0, 1}, FOLLOW(A) = {3}\
FIRST (B) = {2, 0 1, 3}, FOLLOW(B) = {`$`, 0, 1, 3}\

can generate the LL(1) parsing table by using FIRST (the filed need to fill) and use FOLLOW to help something like the ε case. (if the FIRST(A) have ε, then use FOLLOW(A) to fill the table)
| | 0 | 1 | 2 | 3 | `$` |
|---|---|---|---|---|---|
| S | S -> 0 | S -> 1SB | | | |
| A | A -> SA | A -> SA | |A -> ε | |
| B | B-A3 | B -> A3 | B -> 2S3 | B -> A3 | |
#### LL(1) parsing table
| Non-terminal | Terminal | Production |
|--------------|----------|------------|
| E            | int      | E -> int   |
| E            | (        | E -> ( E ) |  

## bottom-up parsing
This can handle left recursion.
If there has a choice, expand the right-most derivation in reverse order.\
```
E -> E + (E) | int
int + (int) + (int)
E + (int) + (int)
E + (E) + (int)
E + (int)
E + (E)
E
```
- An LR parser tracing rightmost derivation in reverse order.
in book |> are using dot, but not very visible so slide use |>

### shift and reduce
- Shift
  - move the |> once to the token
  - push a terminal on the stack
- reduce
  - change back the left-hand side of |> 
  - Reduce pops 0 or more symbols off of the stack (production RHS) and pushes a non-terminal on the stack (production LHS)
```
E -> E + (E) | int
|> int + (int) + (int)$ 
int |> + (int) + (int)$ // shift
E |> + (int) + (int)$ // reduce E -> int
E + (int |>) + (int)$ // shift 3
E + (E |>) + (int)$ // reduce
E + (E) |> + (int)$ // shift 
E + (int)$ // reduce
E + (int |>)$ // shift
E + (E |>)$ // reduce
E + (E)|> $ // shift
E |> $ // reduce
```

### LR(1) parsing
add a DFA to handle the reduce and shift. (state change is shift and terminal state is reduce) Each time after after the terminal state will keep the |> position and the stack and start from the begin state again until accept.

Can use the table to present DFA.

LR(1) mean 1 lookahead symbol to make parsing decision.\
```
X -> ⍺ |> β a
```
a is the terminal symbol
### LR(0) parsing
An LR(0) item is a production with a dot marking how much of its right-hand side has been recognized. For example, `E -> E · + ( E )` means `E` has been recognized and `+` is expected next. An item with the dot at the end, such as `E -> E + ( E ) ·`, indicates a possible reduction. LR(0) items have no lookahead symbol.

### reduce conflict
```
A -> α |>, int
B -> β |>, int
```
they both have the same lookahead symbol `int` so it will cause reduce conflict. (which production should be used to reduce)
### LALR(1)
Look Ahead LR(1) parsing.
merge similar states in LR(1) to reduce the size of the table. (the lookahead symbol is not important for the state)
```
E -> E + (E), $/+
E -> E + (E), )/$

// merge into 
E -> E + (E), $/+/)
```
#### reduce-reduce conflict
in LALR(1) parsing, if two states have the same production but different lookahead symbols, it will cause reduce-reduce conflict.
But in practice, it is very rare. 

## Bison
```
partA
%{C code
%}
%token T_if T_then T_else //define token

%nonassoc '=' '<' '>' 
%left '+' '-'
%left '*' '/' // more priority will put in the bottom (different then flex)

%union {
  int i;
  double f;
  char str[80];
}
%token<i> T_id // terminal symbol
%type<f> expression
%%
partB
// grammar rule: semantic actions
program : {count=0;} block_list
          {printf("Count = %d\n", count);}
block_list : /* nothing */
           | block_list block {count++;}
           ;
block : "begin" block_list "end"
      ;

expression : 
    term {$$ = $1;}
    | expression '+' term {$$ = $1 + $3;}
    ;
    // term is the 3rd symbol so $3
%%
partC
// C code 
int main () {
  yyparse();
}
```

yylex can write by self in partC but usually use flex to generate it. (and makefile to compile it)
`nonassoc` is it can't use the same operator in the same expression. (like `a < b < c` is not allowed)
