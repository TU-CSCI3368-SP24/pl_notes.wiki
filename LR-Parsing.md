# LR_Parsing 

## Today's Notetakers: 
- Choudhry Abdullah

E -> E+E
        E x E
        Int

The LL parsing doesn’t have an idea when it’s reading the first E (expression) that it’s an addition expression. 

Algorithm for LL parsing. 
Find leftmore expression
Using NT and next Token expand
Consume matching Token for T

It might work for reverse polish notation. The takeaway is you don’t know which component to build the tree from. 

In the expression 7*3+7

For the + token we need the result of everything to it’s left. 





Grammar

S  -> 	a E b
	a F
E ->	F x
F ->	y

Data:
Stream of token
Stack of elements (NT union T)
What are we building 

Operation:
Shift - accept token stream, put on stack
Reduce - pop elements from stack for a production for target

0. E -> E+int
1.        E x int
 2.       Int


Stream 7 * 3 + 4
Stack = $
Target = E

Step 1 shift 7 and put on stack, use grammar rule 2 to expand 7 to int,  and pointer moves to *. Shift * on to the stack. Shift 3 on to the stack. Reduce 3 using rule 2 . Then reduce the 3 things in the stack using rule 1 7 * 3.  We shift the +. We shift the 8. Reduce 8 by rule 2. And then reduce the 3 things in the stack using rule 0. 

The state has multiple items in them and the items are grammar rules. 

The target is not always going to be a non terminal like E instead something like and call it state

 E -> .E+int
         .E x int
.        .Int

So when 7 gets read 

It becomes Int.

There is a goto step after reduce which remember the state the item was pushed on to the stack and it return to the state after reduce.


I found this video helpful in explaining

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE) 
