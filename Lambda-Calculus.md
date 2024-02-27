
A programming language is an implementation of a model of computation.



We are starting with a functional language, so what is our model of computation?

Some of the fundamental things you can do with a function is define them, call them, and pass them variables

The things we need for functions are 
Variables
Function Applications
Body


The grammar for a functional languages is

v -> var
	| Λ Λ
	| λ var Λ

By definition, function application are left associative



lambdas by default do nothing
We say that the variables are closed if all variables go to λ
λ x (λ.x) closed
λ x (λ.xz) open
We can close a function by having the lambda take an expression
λ z (λx.xz) closed


Basic lambda functions:
id : λ x. x
Application : λ y . f y equiv f
λ x . λ y . x y


When we call (λ x . x) (λ x y . y) if evaluates to (λ x y . y)
Substitution Operation: (λ x . E) M = E[x:=M]
Substitution Example: 
(λ x . (λ b . b + 1) x) 8 -> Sub (λ b . b + 1) for x
(λ b . b + 1) 8 = 8 + 1

(λ x . (λ b . b + x) x ) 8  = (λ b . b + 8) 8 = 8 + 8

(λ x . (λ g . g(g x))(λ y . y + x)8 = 
(λ g . g(x)(λ y . y + x) [x := 8]

Recursive Definition of Substitution

E [x:=N]

Y [x:=N] = | y if x != y
	   | N otherwise
	
	(M P) [x:=N] = (M[x:=N]) (P[x:=N])

	(λ y . M) [x:=N] =  | λ y . (M[x:=N]) if x != y
				   | λ y . M otherwise

With these rules, we have defined the rules of lambda calculus!

Elimination Construct

Every type of data must have an introduction construct and an elimination construct, how do you create them and how do you destroy them?

Boolean constructs (==, &&, ||) are both introduction constructs and elimination constructs

How do we eliminate numbers? Or how do we use an integer in a way that doesnt result in an integer? 

Iter :: Int -> (a -> a -> a -> a)
Iter 0 f x = x
Iter n f x = iter (n-1) f ( f x )



This means that 0 = (iter 0) = λ f . λ x x
   1 = (iter 1) = λ f . λ x . f x
   2 = (iter 2) = λ f . λ x . f (f x)
