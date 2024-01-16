
# State Machines

## Today's Notetakers: 
- Nathan Early 
- Wen Lee


### Introduction + (1) Syntax and (2) Semantics
- Syntax: the shape of things, this will be broken into two parts
     - 1) Lexing: recognizing words 
          - Appropriate words in the language
     - 2) Parsing: recognizing “sentences”
          - Compound words within the language
          - Compositional structure of our language 
- Semantics: the meaning of things
- Programming languages vs human language
     - Programming language has good structure and direct 
     - human languages tend to have arbitrary structure and semantic is not compositional 
          - this means that human language relies on subtext and denotation more than direct meaning sometimes
 
#### Lexing
- Taking a stream of characters to stream of tokens 
     - Token: 
          - Category or type and string or lexeme (“” or <>)
               - Ex: <integer “3231”> 

### Deterministic Finite Automaton (DFA) 
**Example (theoretical syntax):** ( {q,r}, {a,b}, {(q,a,r)}, q, {r} )
- has five parts, **states**, **alphabet**, **transitions**, **initial / star states**, **accepting state(s)**

#### States
- a set _Q_ of states
#### Alphabet 
- A set _sigma_ of letters
#### Transitions
- represented as relations/functions, _delta_: Q x Sigma -> Q &emsp;( given a set of states and a character return a set of states )
- state machine needs to have a transition from every state on every character in the alphabet 
#### Start States
- an initial state _q_0_
#### Accept States
- a set of accepting or final states _F_
- an input string is accepted if it terminates in an accept state

**For example:**
Given a DFA _A_ and a word _w_, the run of _A_ on _w_ is the sequence of states _p_0...p_n_

**where:**

&emsp;1) _p_0_ = q_0 &emsp;( _p_0_ is the start state )

&emsp;2) _p_i_ = delta(p_{i-1}, w_{i-1})

&emsp;3) the run is accepted if _p_n_ is an element of _F_ &emsp;( accept the input string if the terminal character of the string exists in the set of accept states )

### Non Deterministic Finite Automaton (NFA)
- also has five parts
- a set Q of states
- a set Sigma of letters
- a transition function Delta: Q x Sigma -> P(Q) &emsp;( given a set of states and a character return the **powerset** of states )
- an initial state q_0 &emsp;(can be a set)
- and a set of accepting states F

For example, for a run on an NFA:

&emsp;1) p_0 = q_0 (p_0 is a start state)

&emsp;2) p_i+1 -> delta(p_i, w_{i-1}), for i = 0, ... n-1 &emsp;( run is accepted if p_i+1 is the outcome of any transition function, delta )

**All NFAs can be converted into an equivalent DFA**

For any state machine it does not matter how you reach an accept state - so long as you reach one
- because of this, in NFAs we can merge repetitive children in the tree and form a directed acyclic graph (DAG)
  - similar to a tree but a node can have two parents



**Today's Notes attached below**


**Examples explained in class written in detail** : ₍˄·͈༝·͈˄₎◞ [Wen Personal Notes](https://docs.google.com/document/d/1dMqONfMqweN2ueaJ8w75hmSRIf8qZXpCVbuooZVVtbA/edit?usp=sharing)
![Programming Languages Page-1- 1705440038253](https://github.com/TU-CSCI3368-SP24/pl_notes/assets/69739390/c177ce8e-8e48-493d-b6a1-4e5197256bf5)


