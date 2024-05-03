A Stack-Based Programming Language is a language whose entire operation is on one or multiple stacks.

Typically, operations are performed in reverse polish notation.
Stack-based algorithms consider data, by utilizing one piece of data from atop the stack, and returning data back atop the stack. 

Stack-based programming languages are particularly popular for esoteric languages—languages that are purposefully chaotic or funny or hard-to-use.

Let's look at a few!

## Forth 101

Forth is a procedural, concatenative, stack-oriented programming language and IDE.
It was invented in 1970 by Charles H. Moore to control telescopes. It's been used to guide European space probes and to make Atari games, but has lost widespread use over the years. Some people have started using it more recently though, because it's just kind of cool.

Concatenative means every expression is a function and is written in sequence, and Forth was the first one of its kind!

There are no types in Forth. It's completely typeless---everything is a 'word'.

You can fit an entire environment—including compiler, editor, and user programs—in memory on an 8-bit system. You could easily put a whole Forth system on an Arduino!

### Using Forth

You can use forth via an interactive shell and compiler, using subroutines called “words”.
- Words can be defined and redefined without recompiling. All syntactic elements are defined as words. 
- A stack is used to pass parameters between words.
- Words are stored in a tree dictionary where each node points to a compiled definition for the word contained within it.

Typing a number into the shell like `3` pushes that number to our stack. To pop and display it, use `.`. You can also pop it but not display it with the `DROP` word. Also, there's normal math operations. You can run something like `3 3 *`, which pushes 3, pushes 3, pops them both and multiplies, then puts the result (9) on the stack. Popping too many values gives a stack underflow error, which may or may not return a value depending on the implementation.

`DUP` duplicates the value on the top of the stack. So, if our stack has 9 on it, then `DUP` will put another nine on the top.

#### Defining Words

Let's define our own words! 

**DON'T FORGET THE SPACES~!** Since everything is a word, it all has to be space-delimited.
```forth
: STAR ( -- ) 42 EMIT ;
```
^^ This adds a word to our Forth dictionary that pushes the value 42 to the stack, then the EMIT keyword outputs its ascii value. So, if you type `STAR` into the shell it should output a `*`. 💯 

We declare a word with a colon, then the name of our word, then we use a comment* to denote the state of the stack before and after the word runs.
Then we put our instructions that we want to run inside the subroutine, then a semicolon to end our definition.

*For example, putting `(n -- x y)` denotes that our word is going to pop something off the stack and push two values on the stack. Comments are anything inside parenthesis.

Since everything is a word, we can even redefine numbers!
`: 2 5;` will redefine 2 to be equal to 5! OMG!

#### Loops

We can also do loops!

In Forth, you do this by specifying a beginning number and an ending number (in reverse order) before the word DO. Then you put the words which you want to have repeated between the words DO and LOOP. For example

`: TEST! 10 0 DO CR ." Hello "  LOOP ;`

#### More example Forth code.

`: STARS ( n -- ) 0 DO STAR LOOP ;` defines a STARS word that loops from 0 to the number on the stack, calling STAR which we defined before.

`: SQUARE (n -- ) DUP 0 DO DUP STARS CR LOOP DROP ;` creates another loop that makes a square of stars!

```
CR 4 SQUARE ok
****
****
****
****
```

If you want to learn more about Forth, check out this [link](https://skilldrick.github.io/easyforth/)! It's really simple and helpful.

## Piet

Piet is a stack-based esoteric programming language in which programs are images that look like abstract paintings!
Invented by David Morgan-Mar and is named after artist Piet Mondrian.

Piet uses 20 colors and operations are determined by change in hue and lightness between “color blocks”, based on the current location of the Direction Pointer and Codel Chooser. If you'd like to read the program execution steps and learn how to code in Piet, check [the language specification](https://www.dangermouse.net/esoteric/piet.html) out.

Check [this](https://gabriellesc.github.io/piet/) out to easily start coding in Piet for yourself!

Here are some example Piet programs:

![Cowsay](https://www.dangermouse.net/esoteric/piet/cowsay_big.png)
![Prints "TETRIS"](https://www.dangermouse.net/esoteric/piet/tetris_big.png)
![Hello World!](https://www.dangermouse.net/esoteric/piet/hw4-5.gif)

### Deliverable

I wrote a Piet interpreter and Forth translator if you wanna play with it! --> [https://github.com/svader0/piet_tool](https://github.com/svader0/piet_tool)

This image (it's very small in size) prints "FOGARTY" if you run it!

![https://github.com/TU-CSCI3368-SP24/pl_notes/blob/main/FORGARTY_PIET.png?raw=true](https://github.com/TU-CSCI3368-SP24/pl_notes/blob/main/FORGARTY_PIET.png?raw=true)