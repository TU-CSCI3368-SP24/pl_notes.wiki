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
