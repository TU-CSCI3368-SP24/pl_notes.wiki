# Lexing
- 1) Lexing: Identifying things (SYNTAX) 
     - example: 17 + 3 * 429 → <I, 17> <OP, +> <I, 3>, <OP, *> <I, 429>
     - data Token= IntTok Int | OpTok op 
          - We have broken things into stuff but we want to see how things are connected 
- 2) Parsing: Connecting/ grouping things (SYNTAX) 
     - Parsing wants to from a sequence of grammar to an Abstract Syntax tree 
     - example: 17 + 3 * 429 
          - 1) Addition 
          - 2) Multiplication 
                  - Left to right; top to bottom 
                  - We have a tree now (Abstract Syntax Tree) 
     - Ex: We can abstract our nodes 
          - If we can reduce our node to 3 instead of 6; it means it can move from being concrete to an abstract syntax tree 
- 3) Evaluating things (Semantics) 

## Two Components: 
- Terminals (Token Types; Uppercase) 
     - When we write a grammar, we will write them by token categories
- Non-terminals (Parts of Speech; Lowercase) 
     - Clauses that are not atomic, can be broken into smaller parts
          - Ex: Sentence is a Noun Phrase, verb, Preposition Phrase 
               - S → NP verb PP 
               - NP → determinant noun 
               - PP → preposition NP 
- Those with both Terminals and Non-terminals are called the sentenial form! We describe these are a production: 
- More example: 
     - S → aSb | epsilon 
          - Valid strings from the grammar: 
          - Epsilon, ab, aabb, aaabbb, etc… 
     - We can write this as a tree 
       
<img width="418" alt="Screenshot 2024-02-01 at 6 47 42 PM" src="https://github.com/TU-CSCI3368-SP24/pl_notes/assets/69739390/91e59fe7-c800-4618-be4d-2a603884fa19">


- A collection of productions are called a Grammar 
     - Grammar can describe the structure of a language 
- We can categorize grammars onto basic properties 
     - Ex: 
          - 1) N → digit N 
          - 2) N → .R 
          - 3) N → epsilon 
          - 4) R → digit R 
          - 5) R → Epsilon 
               - What it accepts: Positive floating point numbers and integers
               - This is regular ! This is a regular expression and called a right linear grammar, these are as expressive as NFA, DFA, et 
                    - This corresponds to regular expression 
          - A grammar is recursive if any nonterminal can expand to it’s sentential form; also called indirectly recursive 
- If a grammar is left recursive, that means terminals are the first thing in the production
     - Ex: 
          - S → Sa
          -   | Sb
          -   | c
               - Trying to make cba
- If a grammar is ambiguous, there are multiple ways to expand it 
     - E → int 
     -   | float 
     -   | E + E 
          - This is an ambiguous grammar because we could have the following

<img width="317" alt="Screenshot 2024-02-01 at 6 59 41 PM" src="https://github.com/TU-CSCI3368-SP24/pl_notes/assets/69739390/0a41ea12-d9b1-416d-ae2f-bc24b1431abc">
         - This grammar has double-ended recursion because there are insane number of ways to parse it 

- Left vs right order associative: 
     - Addition it doesn’t matter but subtraction it does, therefore we need to figure out what we need to do for this language 

<img width="255" alt="Screenshot 2024-02-01 at 7 01 50 PM" src="https://github.com/TU-CSCI3368-SP24/pl_notes/assets/69739390/ec021338-28a9-4152-9c81-36eaec9ec8e6">


- Example: 
     - E → if E then E else E 
     -      | if E then E 
     -      | int 
          - Doctors hate this one cure to demansia: Vim 
          - Dangling else problem: 
                - When we want to fix the ambiguity, we want it to accept the same string where we can write a single parse tree 

<img width="427" alt="Screenshot 2024-02-01 at 7 03 23 PM" src="https://github.com/TU-CSCI3368-SP24/pl_notes/assets/69739390/ac18ef22-89ff-4b58-804d-91a4ac9a87f1">

<img width="454" alt="Screenshot 2024-02-01 at 7 03 41 PM" src="https://github.com/TU-CSCI3368-SP24/pl_notes/assets/69739390/e93caf79-ca0c-4939-8fcb-9c4be6a6c650">

     - We are following C (left side) because we are stupid 
          - To fix this problem of getting the else to the closest if, then; we add a new non-Terminal 




















# LL Parsing

## Motivating the Problem
Recall that we can re-write an ambiguous grammar to force an order of operations:

$E \to E+E$

$\quad \quad | \space E \times E$

$E_1 \to E_1+E_1$

$\quad \quad | \space T$

$T \to T \times T$

$\quad \quad | \space F$

$T \to int$

This continues until an initial grammar can be made unambiguous for any given number of operations. So what we want to build is a program that takes a grammar `G` with a series of productions and a list of tokens `[Token]` and outputs an [abstract syntax tree (AST)](https://en.wikipedia.org/wiki/Abstract_syntax_tree).

## LL(1) Parsing

Parsing can be accomplished by expanding an expression by a series of rules by looking ahead at the input tokens. This variant of an `LL` parser is called an `LL(k)` parser, where k is the look-ahead value.

Consider a reverse polish notation expression: 

$+ \times 734$

The productions can be chosen by looking at the next token in the sequence. This example would be a `LL(1)` parser, because it's look-ahead value would be `1`, and the next expanded expression will always be the leftmost. Princeton has [a neat visualizer](https://www.cs.princeton.edu/courses/archive/spring20/cos320/LL1/) for this process.

### Algorithm for LL(1) parsing

1. Find leftmost unexpanded node in tree
1. If the node has a NT, use that NT and next Token in the stream to choose a rule to expand by
1. If the node has a terminal, consume matching Token for the terminal.

### Implementation in Haskell

```haskell
data Token = IntTok Int | MultTok | PlusTok deriving (Show, Eq)
data Expr = MultExpr Expr Expr | PlusExpr Expr Expr | IntExpr Int deriving (Show, Eq)

parse :: [Token] -> Expr
parse tokens = fst $ parseE toks

parseE :: [Token] -> (Expr, [Token])
parseE (PlusTok:toks) =
    let (left, toks') = parseE toks
        (right, toks'') = parseE toks'
        tree = plusExpr left right
        in (tree, toks'')

parseE :: [Token] -> (Expr, [Token])
parseE (MultTok:toks) =
    let (left, toks') = parseE toks
        (right, toks'') = parseE toks'
        tree = multExpr left right
        in (tree, toks'')

parseE ((IntTok x):toks) = (IntExpr x, toks)
```

### Limitations

Clearly, this method of parsing is simple but does not work for other notations. Take the infix expression:

$7 \times 3 + 4$

Who's productions must be chosen by looking ahead in the sequence of tokens. Now, we must change the parser to accommodate the new grammar. To clarify, leftmost recursion makes a grammar _not suitable_ for `LL(1)` parsing.

## Additional Resources

[Wikipedia](https://en.wikipedia.org/wiki/LL_parser) provides a good overview of LL parsing, and [Cornell](https://www.cs.cornell.edu/courses/cs4120/2023sp/notes.html?id=topdown) goes a little more in depth. Princeton has [a neat visualizer](https://www.cs.princeton.edu/courses/archive/spring20/cos320/LL1/) to better understand how LL parsing works.
