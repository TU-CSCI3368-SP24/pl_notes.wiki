# Title: Exploring Lambda Calculus: Booleans, Church Numerals, and Basic Functions
Date: 2-22-2024

This lecture delved into the foundational aspects of lambda calculus, focusing on the representation and manipulation of Booleans, Church numerals, and basic operations such as addition, multiplication, and comparison. The lecture methodically broke down complex concepts into understandable segments, using a conversational style to engage with the intricacies of lambda calculus and its application in programming languages.

The key concept is that types in the lambda calculus are encoded as their own destructions. We cover a few examples here

## Booleans in the Lambda Calculus

- Booleans are represented as functions that take two values (true case and false case) and return one based on the condition. True and false are represented as lambda expressions that choose between these two cases.
- **If-Then-Else Construct:** A foundational construct in many programming languages, represented in lambda calculus as a choice between two paths based on a Boolean condition. Each Boolean is it's own if/then/else construct.

- **Q:** How are Booleans encoded and used in lambda calculus?
- **A:** Booleans are encoded as functions that take two paths (true and false) and choose one based on the condition. They are used in conditional expressions and operations that depend on true/false evaluations.

```
λ tc fc . if b then tc else fc
True —> λ tc fc • tc
False —> λ tc fc • fc
```

## Church Numerals: Naturals in the Lambda Calculus
- **Church Numerals:** The lambda calculus represent natural numbers by encoding the process of applying a function a specific number of times. A church numeral is thus a function that takes two inputs: a function `f` and base case `x`, and applies `f` to `x` a certain number of times. For example, the number 0 is represented by a function that does not apply the input function at all, while 1 represents a single application.
- **Operations on Church Numerals:** The lecture explored how to perform basic arithmetic operations like addition and multiplication using Church numerals, emphasizing the conceptual underpinnings rather than specific implementations.
- **Comparisons and Subtraction:** Techniques for comparing Church numerals and the challenges of implementing subtraction were discussed, highlighting the limitations and creative solutions within lambda calculus. While not covered in detail, the idea of an idempotent function (a function that yield the same result regardless of how many times they are applied) is useful: if we can create a function that ignores the first application, we can subtract.

- **Q:** What are Church numerals and how do they represent numbers?
- **A:** Church numerals are a way of representing natural numbers in lambda calculus by encoding the number of times a function is applied. Each numeral is a function that applies another function a specific number of times to an argument.
- **Q:** How is subtraction handled in lambda calculus?
- **A:** Subtraction poses challenges in lambda calculus due to its basis in function application. While not covered in detail in this lecture, the concept involves creative approaches like idempotent functions and the avoidance of negative numbers.

## Tuples and Unions
- **Constructing and Using Tuples:** The concept of pairs or tuples was introduced as a way to store and manipulate multiple values within lambda calculus, including the implementation of functions to access and operate on these values. Tuples are their own pattern-matching: a tuple in the lambda calculus takes a function, and passes two values to the function.
- **Unions and Pattern Matching:** The lecture touched on the representation of union types and the use of pattern matching to work with these types, setting the stage for more advanced data structure manipulation. Unions are case expressions: they take two functions, and pass a value to one of them - depending on which part of the union this instance is. 
- **Recursive Functions and Factorial Example:** The discussion concluded with the challenge of expressing recursive functions, like the factorial function, in lambda calculus due to the absence of named functions, hinting at topics for future exploration.

- **Q:** How do tuples and unions work in lambda calculus?
- **A:** Tuples are represented as functions that can apply their contained values to another function, effectively unpacking the tuple. Unions are managed through pattern matching, with functions representing different cases (left or right) of the union.
