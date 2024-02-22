# LR_Parsing 

* Today's Notetakers:  - Choudhry Abdullah

## Motivation

```
E -> E+E
  | E x E
  | Int
```

Consider the above grammar, when parsing `7+3x2`, an [LL parser](https://github.com/TU-CSCI3368-SP24/pl_notes/wiki/Grammars#ll1-parsing) doesn’t have an idea when it’s peeking at the 7 that it should build an addition (or multiplication) expression.  So while LL(1) parsing works for reverse polish notation, for infix expressions it doesn't know which component to build the tree from. 

For an LR parser, we will not decide which production to use until we have all the components. This means we will build bottom-up, instead of top-down.

## LR Parsing - High Level

### Data available to the LR parser:
* Stream of token
* Stack of elements (NT union T)
* What we are trying to build

### Operations:
Shift - accept token stream, put on stack
Reduce - pop elements from stack for a production for target

#### Example:

```
 0. E -> E+int
 1.    | E x int
 2.    | Int
```

| Step | Stream | Stack | Summary |
| ---- | ------ | ----- | ------ |
| 0    | 7 * 3 | $  | Starting state     |
| 1 - Shift | * 3 | 7 | Shift 7 to stack   | 
| 2 - Reduce | * 3 | `E(7)` | build an E using the 7 on the stack and rule 2 |
| 3 - Shift | 3  | `E(7)`, * | Shift * to stack |
| 4 - Shift | | `E(7)`, *, 3 | Shift 3 to stack |
| 5 - Reduce| | `E(E(7), *, 3)` | Reduce all 3 things in the stack by rule 1 |

###  Items and States
We need to know what we are trying to build, in order to know what rules we can reduce by. Without more information, we have to compare each rule to the stack, and we may have ambiguity in which one is right to use. To clarify these, we use items and states.
* An item is a production marked by a `.` in the current location. Everything to the left of the `.` should be on the stack, everything to the right has yet to be build.
* A state is a set of items. 

For example, the initial state would have nothing on the stack, and we could be using any rule.
```
i: E -> . E+int
   E -> . E x int
   E -> . Int
```

### Shifting
When we shift, we will remove a token from the stream, and push it onto the stack as a singleton node. When we do so, we will change the state by moving the `.` across the corresponding terminal. If a rule does not have that terminal, we drop it from the next state. Thus from `i` on a `7` we would go to:

```
ii: E -> Int .
```

We will also keep track of what state we were in when the token was originally put on the stack, before we changed state.

### Reduce
When we reduce, we will remove nodes from the stack to match a production in our state. That production must have the `.` at the end: that would mean all the required items are to the left of the `.`, and thus on the stack. When we do so, we return to the state that the left-most token was in. In our example, we reduce the `7` on the stack by the production `E -> Int`, and would return back to state `i`.

Every reduce is immediately followed by a goto.

### Goto
When we goto, we push the newly constructed node back onto the stack, Just like a shift, we will keep track of the state we are in before we pushed. However, in a goto we are pushing a non-terminal instead of a terminal: thus we will change our state by moving the `.` across the nonterminals. From state `i`, after pushing an `E -> Int` onto the stack, we would go to:

```
iii: E -> E . + int
   E -> E . x int
```


I found this video helpful in explaining

[![IMAGE ALT TEXT HERE](https://www.youtube.com/watch?v=8UDWd-Axd5A/0.jpg)](https://www.youtube.com/watch?v=8UDWd-Axd5A) 


Random sample grammar:

```
S  -> 	a E b
   |    a F
E ->	F x
F ->	y
```