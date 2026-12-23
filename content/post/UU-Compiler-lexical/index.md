---
title: UU Compiler Lexical Analysis
date: 2026-12-16 0:00:00.000000000 +0100 CET
tags: [UUIT, Compiler]
categories: [UU Compiler]
math: true
---

## Lexical Analysis

split the input into tokens by categorizing (like `keywords`, `identifiers`, `operators`, `literals`, etc.) 

It can easily to be parsing after the lexical analysis.
- Converts data early
- discards “uninteresting” tokens (like whitespace and comments)
### tokens 
tokens are set of stings
- `Identifier`: starting if letters or digits, stating with a letter
- `Integer`: sequence of digits
- `keyword`: `if`, `else`, `while`, ...
- `whitespace`: non-empty sequence of whitespace characters (providing syntax error messages. Or like python's rule of whitespace needed)
- `relation` like `==`, `!=`, `<`, `>`, `<=`, `>=`
- `(`, `)`, `{`, `}`, `[`, `]`
### steps
1. Define the finite set of tokens
2. Describe which strings belong to each token

### lookahead
#### Lexical analysis in FORTRAN
in FORTRAN, the whitespace is not significant.
```
TE ST = 1

TEST=1
```

Lookahead: it need to look ahead to determine the token. For example
```
DO 10 I = 1, 10
DO 10 I = 1. 10
```
one is a loop, the other is a variable assignment. The lexical analyzer needs to look ahead `.`, `,`to determine which one it is.

#### PL/1
keywords can be used as identifiers. 
For example
```
IF THEN THEN THEN = ELSE; ELSE ELSE = IF
```
#### Modern true crime C++ 
```
vector<vector<int>> myVector
vector < vector < int >> myVector
(vector < (vector < (int >> myVector)))
```
### Regular languages
- Simple and useful theory
- Easy to understand
- Efficient implementation
### compound regex

'c' = {"c"}
ε = {""}
Union: A+B = {s|s ∈ A or s ∈ B}
Concatenation: AB = {st|s ∈ A and t ∈ B}
Iteration:
$$
\begin{aligned}
A^* &= \bigcup_{i \geq 0} A^i, \\
\text{where}\quad A^i &= \underbrace{A \cdots A}_{i \text{ times}}.
\end{aligned}
$$

<!-- # regex in EXAM -->
<!-- in exam [a-zA-Z] is allow, but like '(-)?' should write (ε|-) will be better -->
## Implementation
Lexical Specification -> Regular expressions -> NFA -> DFA -> Table-driven Implementation of DFA
### Lexical Specification
1. Select a set of tokens
2. Write a regular expression (pattern) for the lexemes of each token
3. Construct R, a regular expression matching all lexemes for all tokens(in priority of each lexemes)
4. Let input be $x_1  ... x_n$  
it will eat as much identifier as it can, so it can, so it will take `if`as keyword not `i` and `f` as identifier  
also won't take `if3` to `if`
5. It must be that $x_1…x_i ∈ L(R_j)$ for some i and j (if there is a choice, pick the smallest such j)
6. Report token j, remove $x_1…x_i$ from input and go to step 4  
### Whitespace
1. We could create a token Whitespace
Whitespace = (‘ ’ + ‘\n’ + ‘\t’)+
   -  We could also add comments in there
   - An input " \t\n 555 " is transformed into
Whitespace Integer Whitespace  
2. Lexical analyzer skips spaces (not always!)
   - Modify step 5 from before as follows:
It must be that xk ... xi ∈ L(Rj) for some j such
that x1 ... xk-1 ∈ L(Whitespace)
   -   Parser is not bothered with spaces 
   
 Lexical analysis tools allow the writing of:
R = R1 + ... + Rn + Error
- Token Error matches if nothing else matches
cause lexical error
### NFA, DFA
#### Deterministic Finite Automata (DFA)
- One transition per input per state
- No ε-moves
#### Non-deterministic Finite Automata (NFA)
- Can have multiple transitions for one input in a given state
-  Can have ε-moves
## Flex (Fast Lexical Analyzer Generator)
example.l
```flex
part A (define lexical) 
// e.g. EOF, characters, digits, whitespace 
#define T_EOF 0
#define T_PRINT 123 // we can handle it as a keyword
#define T_IF 789
#define T_ELSE 790

#define T_INTEGER 800

int linenum = 0; 

D [0-9]
L [a-zA-Z]
W [ \t\n]

%%
part B (define keywords)
// e.g. keywords, ignore comment and white space, the showup of '.' only will error. 
"print" { return T_PRINT }
"if" { return T_IF }
"else" { return T_ELSE }

{D}+ { return T_INTEGER }
{W}+ {/*nothing*/}
[\+\-\*] { return yytext[0]; } // ascii of these character, so the token will be the operator's ascii code

%%  
part C (c lang, like error handling)

void ERROR (const char msg [])
    fprintf (stderr, "ERROR: %c in line %d\n", yytext[0], linenum) ;
    exit (1);
 }
int main ()
    int token;
    do {
    token = yylex();
    'printf ("token=%d, lexeme=\"%s\"\n",
    token, yytext);
    } while (token != T_eof);
return o;
```
```
flex example.l
gcc -o lexer example.yy.c
```
## lex.yy.c
it contain the code of automata 
```
{   0,
        0,    0,   10,    8,    6,    6,    7,    5,    4,    4,
        4,    4,    6,    5,    4,    4,    2,    4,    4,    4,
        3,    4,    1,    0
    } ;
```
